# Налаштування Meta Pixel для воронки "Кнопка Бабло"

**Продукт:** Як заробити перші $100 з AI-інструментами
**Ціна:** $9.99
**Сайт:** knopka-bablo.vercel.app

---

## 1. Створення Meta Pixel у Business Manager

### Крок за кроком:

1. Перейдіть на [business.facebook.com](https://business.facebook.com)
2. Відкрийте **Business Settings** (Налаштування компанії)
3. У лівому меню оберіть **Data Sources** → **Pixels**
4. Натисніть **Add** (Додати)
5. Введіть назву пікселя: `KnopkaBablo-Pixel`
6. Введіть URL сайту: `https://knopka-bablo.vercel.app`
7. Натисніть **Continue** (Продовжити)
8. Оберіть **Install code manually** (Встановити код вручну)
9. Скопіюйте ID пікселя — він знадобиться далі

---

## 2. Базовий код пікселя

Вставте цей код у секцію `<head>` **кожної** HTML-сторінки вашого сайту (index.html, checkout.html, thankyou.html):

```html
<!-- Meta Pixel Code -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
<noscript>
  <img height="1" width="1" style="display:none"
       src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"/>
</noscript>
<!-- End Meta Pixel Code -->
```

> **ВАЖЛИВО:** Замініть `YOUR_PIXEL_ID` на ваш реальний ID пікселя з Business Manager.

---

## 3. Трекінг подій (Events)

### 3.1 PageView — всі сторінки

Ця подія вже включена в базовий код пікселя (`fbq('track', 'PageView')`). Вона спрацьовує автоматично при завантаженні кожної сторінки. Нічого додатково робити не потрібно.

**Де:** index.html, checkout.html, thankyou.html (вже є в базовому коді)

---

### 3.2 ViewContent — лендінг (index.html)

Додайте цей код у `index.html` **після** базового коду пікселя, перед закриваючим тегом `</head>` або в кінці `<body>`:

```html
<!-- ViewContent Event — Landing Page -->
<script>
  fbq('track', 'ViewContent', {
    content_name: 'Як заробити перші $100 з AI-інструментами',
    content_category: 'Digital Product',
    content_type: 'product',
    value: 9.99,
    currency: 'USD'
  });
</script>
```

**Де вставити:** тільки в `index.html` (лендінг)

---

### 3.3 InitiateCheckout — сторінка оплати (checkout.html)

Додайте цей код у `checkout.html`:

```html
<!-- InitiateCheckout Event — Checkout Page -->
<script>
  fbq('track', 'InitiateCheckout', {
    content_name: 'Як заробити перші $100 з AI-інструментами',
    content_category: 'Digital Product',
    value: 9.99,
    currency: 'USD',
    num_items: 1
  });
</script>
```

**Де вставити:** тільки в `checkout.html` (сторінка оплати)

---

### 3.4 Purchase — сторінка подяки (thankyou.html)

Додайте цей код у `thankyou.html`:

```html
<!-- Purchase Event — Thank You Page -->
<script>
  fbq('track', 'Purchase', {
    content_name: 'Як заробити перші $100 з AI-інструментами',
    content_type: 'product',
    value: 9.99,
    currency: 'USD',
    num_items: 1
  });
</script>
```

**Де вставити:** тільки в `thankyou.html` (сторінка подяки після оплати)

---

## 4. Зведена таблиця подій

| Подія | Сторінка | Файл | Коли спрацьовує |
|-------|----------|------|-----------------|
| PageView | Всі | index.html, checkout.html, thankyou.html | При завантаженні сторінки |
| ViewContent | Лендінг | index.html | При перегляді лендінгу |
| InitiateCheckout | Оплата | checkout.html | При відкритті сторінки оплати |
| Purchase | Подяка | thankyou.html | Після успішної оплати |

---

## 5. Тестування з Meta Pixel Helper

### Встановлення розширення:

1. Відкрийте Chrome Web Store
2. Знайдіть **Meta Pixel Helper**
3. Натисніть **Add to Chrome** (Додати до Chrome)
4. Після встановлення побачите іконку `</>` у панелі розширень

### Як тестувати:

1. Відкрийте ваш сайт: `https://knopka-bablo.vercel.app`
2. Натисніть на іконку Meta Pixel Helper
3. Перевірте, що відображається:
   - **Зелена галочка** — піксель працює коректно
   - **Жовтий трикутник** — є попередження (прочитайте деталі)
   - **Червоний хрестик** — помилка (потрібно виправити)

### Що перевіряти на кожній сторінці:

| Сторінка | Очікувані події |
|----------|-----------------|
| Лендінг (index.html) | PageView + ViewContent |
| Оплата (checkout.html) | PageView + InitiateCheckout |
| Подяка (thankyou.html) | PageView + Purchase |

### Тестування в Events Manager:

1. Перейдіть до **Events Manager** у Business Manager
2. Оберіть ваш піксель
3. Натисніть **Test Events** (Тестові події)
4. Введіть URL вашого сайту
5. Перейдіть на сайт та виконайте дії
6. Поверніться в Events Manager — події мають з'явитися у реальному часі

---

## 6. Conversions API (CAPI) — серверний трекінг

### Навіщо потрібен CAPI:

- Браузерний піксель блокується AdBlock-ами та iOS 14.5+ обмеженнями
- CAPI відправляє дані напряму з сервера до Meta — обходить блокувальники
- Покращує якість даних для оптимізації рекламних кампаній
- Meta рекомендує використовувати CAPI разом з браузерним пікселем

### Основна концепція:

```
Користувач → Браузерний піксель → Meta (може блокуватися)
Користувач → Ваш сервер → CAPI → Meta (надійний канал)
```

### Варіанти реалізації:

1. **Через партнерську інтеграцію** — якщо ваша платіжна система (Stripe, LemonSqueezy) підтримує Meta CAPI, це найпростіший варіант
2. **Через Vercel Edge Functions** — якщо сайт на Vercel, можна створити серверну функцію, яка відправляє події
3. **Через Google Tag Manager Server-Side** — для більш складних налаштувань

### Мінімальна реалізація для Purchase події:

При обробці оплати на сервері відправляйте POST-запит до Meta:

```
POST https://graph.facebook.com/v18.0/YOUR_PIXEL_ID/events
```

З параметрами:
- `event_name`: Purchase
- `event_time`: Unix timestamp
- `user_data`: email (хешований SHA-256), IP-адреса, User Agent
- `custom_data`: value (9.99), currency (USD)
- `action_source`: website
- `event_source_url`: https://knopka-bablo.vercel.app/thankyou.html

> **Примітка:** Для початку достатньо браузерного пікселя. CAPI додайте пізніше, коли воронка працюватиме стабільно та ви захочете покращити точність даних.

### Дедуплікація подій:

Щоб уникнути подвійного підрахунку (браузер + сервер), додайте `event_id` до обох викликів:

```html
<!-- У браузерному пікселі -->
<script>
  var eventId = 'purchase_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
  fbq('track', 'Purchase', {
    value: 9.99,
    currency: 'USD'
  }, { eventID: eventId });
</script>
```

Використовуйте той самий `event_id` у серверному запиті CAPI.

---

## Контрольний список впровадження

- [ ] Створено піксель у Business Manager
- [ ] Базовий код встановлено на всі 3 сторінки
- [ ] YOUR_PIXEL_ID замінено на реальний ID
- [ ] ViewContent додано на лендінг
- [ ] InitiateCheckout додано на checkout
- [ ] Purchase додано на thankyou
- [ ] Протестовано через Meta Pixel Helper
- [ ] Перевірено в Events Manager → Test Events
- [ ] Всі 4 типи подій відображаються коректно
