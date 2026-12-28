/* =============================================================================
   Service worker: офлайн-кеш приложения + уведомления.
   Меняй CACHE_NAME при обновлении файлов, чтобы телефон подтянул новую версию.
   ============================================================================= */
const CACHE_NAME = 'zadachki-v3';
const ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './icon-180.png',
  './icon-512.png'
];

/* Установка: складываем всё в кеш и сразу активируемся */
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(ASSETS))
      .then(() => self.skipWaiting())
  );
});

/* Активация: удаляем старые кеши, забираем управление открытыми страницами */
self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys()
      .then(keys => Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

/* Запросы: кеш-первый для своих файлов, сеть-первый только для чужих (их у нас нет).
   Навигация всегда отдаёт index.html — даже офлайн. */
self.addEventListener('fetch', event => {
  const req = event.request;
  if (req.method !== 'GET') return;

  let url;
  try { url = new URL(req.url); } catch (e) { return; }
  if (url.origin !== self.location.origin) return;

  event.respondWith((async () => {
    const cache = await caches.open(CACHE_NAME);

    // Навигация (открытие приложения) — из кеша, иначе сеть, иначе всё равно index.html
    if (req.mode === 'navigate') {
      const cachedPage = await cache.match('./index.html');
      if (cachedPage) return cachedPage;
      try {
        const res = await fetch(req);
        cache.put('./index.html', res.clone());
        return res;
      } catch (e) {
        return (await cache.match('./index.html')) || Response.error();
      }
    }

    const hit = await cache.match(req, { ignoreSearch: true });
    if (hit) return hit;

    try {
      const res = await fetch(req);
      if (res && res.status === 200 && res.type === 'basic') {
        cache.put(req, res.clone());
      }
      return res;
    } catch (e) {
      return (await cache.match('./index.html')) || Response.error();
    }
  })());
});

/* Клик по уведомлению: фокусируем уже открытое приложение, иначе открываем заново */
self.addEventListener('notificationclick', event => {
  event.notification.close();
  event.waitUntil((async () => {
    const all = await self.clients.matchAll({ type: 'window', includeUncontrolled: true });
    for (const client of all) {
      if ('focus' in client) {
        try { await client.focus(); return; } catch (e) { /* пробуем следующий */ }
      }
    }
    if (self.clients.openWindow) await self.clients.openWindow('./index.html');
  })());
});

/* Настоящий Web Push (нужен сервер с VAPID-ключами).
   Локальные напоминания работают без этого обработчика; он — для будущего сервера. */
/* Браузер переоформил push-подписку (бывает после долгого простоя).
   Переподписываемся с тем же ключом сервера и просим приложение переслать
   подписку на сервер — иначе уведомления перестанут доходить. */
self.addEventListener('pushsubscriptionchange', event => {
  event.waitUntil((async () => {
    const old = event.oldSubscription;
    if (!old || !old.options) return;
    try {
      const fresh = await self.registration.pushManager.subscribe(old.options);
      const clients = await self.clients.matchAll({ type: 'window', includeUncontrolled: true });
      clients.forEach(client => client.postMessage({ type: 'push-resubscribed', subscription: fresh.toJSON() }));
    } catch (e) {
      // не получилось — приложение переподпишется при следующем открытии
    }
  })());
});

self.addEventListener('push', event => {
  let data = {};
  try { data = event.data ? event.data.json() : {}; } catch (e) { data = {}; }
  const title = data.title || 'Мои задачки';
  const body = data.body || 'Пора выполнить задачу 💪';
  event.waitUntil(
    self.registration.showNotification(title, {
      body: body,
      icon: './icon-180.png',
      badge: './icon-180.png',
      tag: data.tag || 'push',
      data: { url: data.url || './index.html' }
    })
  );
});
