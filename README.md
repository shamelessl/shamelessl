<div align="center">

<img src="assets/gradebook.svg" width="100%" alt="Зачётная книжка. shameless, РТУ МИРЭА, Москва. Проекты: CRM, VelaVPN, Хорус, MCP Browser, Studygram, agent-desktop.">

<a href="https://t.me/ocniligo"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Telegram.svg?variant=secondary&font=geist&logo=telegram&mode=dark"><img alt="Telegram" src="https://shieldcn.dev/badge/Telegram.svg?variant=secondary&font=geist&logo=telegram&mode=light"></picture></a>
<a href="https://drive.google.com/file/d/190evRut3d3Qg3h5WDPJzknQTvE7x60M-/view"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/%D0%9F%D0%BE%D1%80%D1%82%D1%84%D0%BE%D0%BB%D0%B8%D0%BE.svg?variant=secondary&font=geist&logo=googledrive&mode=dark"><img alt="Портфолио" src="https://shieldcn.dev/badge/%D0%9F%D0%BE%D1%80%D1%82%D1%84%D0%BE%D0%BB%D0%B8%D0%BE.svg?variant=secondary&font=geist&logo=googledrive&mode=light"></picture></a>
<a href="https://github.com/shamelessl/engineering-samples"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B%20%D1%81%20%D1%82%D0%B5%D1%81%D1%82%D0%B0%D0%BC%D0%B8.svg?variant=secondary&font=geist&logo=python&mode=dark"><img alt="Примеры с тестами" src="https://shieldcn.dev/badge/%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B%20%D1%81%20%D1%82%D0%B5%D1%81%D1%82%D0%B0%D0%BC%D0%B8.svg?variant=secondary&font=geist&logo=python&mode=light"></picture></a>

</div>

Пишу сервисы на Python и TypeScript, делаю приложения под Windows и инструменты для ИИ-агентов. Живу в Москве, учусь в РТУ МИРЭА, работаю удалённо. Записи в зачётке сделаны моим почерком: линии посчитал Хорус, мой пишущий плоттер.

## Проекты

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/crm.png" alt="CRM для отдела продаж">
      <p><b>CRM для отдела продаж</b><br>Свёл заявки с сайта и Авито, переписку и звонки в одну карточку. Если после передачи клиента другой менеджер уже успел сделать запись, просто вернуть всё назад нельзя.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/velavpn.png" alt="VelaVPN">
      <p><b>VelaVPN</b><br>Клиент для Windows, серверная часть и агент на узлах. Российские сайты и выбранные игры идут напрямую, остальное через VPN.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/horus.png" alt="Хорус">
      <p><b>Хорус</b><br>Плоттер пишет ручкой в тетради. По фотографии определяю, как повёрнут лист. Отдельно проверяю, чтобы перо поднялось, даже если во время настройки закрыли вкладку.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/mcp-browser.png" alt="MCP Browser">
      <p><b>MCP Browser</b><br>Браузер для ИИ-агентов. Дорабатывал восстановление вкладок и обработку обрывов. Если связь пропала сразу после клика, агенту нужно сначала выяснить, принял ли сайт форму.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/studygram.png" alt="Studygram">
      <p><b>Studygram</b><br>Придумал сервис для студентов и веду основную разработку. С чётностью недель вышло интересно. По старому расписанию оба способа расчёта совпали на всех 27 неделях, а в новом семестре разошлись в первый же день.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/agent-desktop.png" alt="agent-desktop">
      <p><b>agent-desktop</b><br>Даёт ИИ-агенту мышь, клавиатуру и окна Windows. Может работать в фоне, не забирая курсор у человека.</p>
    </td>
  </tr>
</table>

## Ещё из опыта

- В видеостудии Virex после сбоя загрузки обрезаю недописанный файл до последней подтверждённой позиции. Исходник не приходится загружать с самого начала.
- В INDUORA проверял, что при ошибке между списанием и приходом остатки на обоих складах остаются прежними. [Пример перемещения](https://github.com/shamelessl/engineering-samples/blob/main/inventory/transfer.md)
- Для OCR дообучал модель на 18 тысячах размеченных строк. Через сервис проходило около 60 тысяч страниц в месяц.
- При восстановлении клиентского приложения сравнивал заново скомпилированный Python с поставкой. У функции могут совпасть все байты инструкций, хотя обработчик исключения потерян. Поэтому отдельно сверял таблицы исключений.

## Что можно проверить самому

| Случай | Где посмотреть |
| --- | --- |
| Два человека правят один заказ. Второй нажал «Сохранить» и получил конфликт. Где теперь его текст? | [Две вкладки Chromium, скриншот и тест](https://github.com/shamelessl/engineering-samples/tree/main/forms) |
| Поиск нашёл верный регламент, а модель дописала одно «не». Ссылка по-прежнему правильная. | [Пример с заявлением и проверка ответа](https://github.com/shamelessl/engineering-samples/tree/main/rag) |
| Сервис не дождался ответа по платежу. Деньги уже могли уйти. | [Сверка с провайдером и инструкция для дежурного](https://github.com/shamelessl/engineering-samples/tree/main/payments) |

Это небольшие примеры на тестовых данных. Собрал их в [engineering-samples](https://github.com/shamelessl/engineering-samples). В каждом можно поменять условие и посмотреть, что сломается.

## Открытый код

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/shamelessl/graphql-profile-api"><img src="assets/profile-api.png" alt="Profile API"></a>
      <p><b><a href="https://github.com/shamelessl/graphql-profile-api">Profile API</a></b><br>Карточка разработчика через GraphQL. PostgreSQL отдаёт её со всеми списками одним запросом, миграции и начальные данные ставятся при запуске.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/shamelessl/max-chat-client"><img src="assets/max-chat.png" alt="MAX Chat"></a>
      <p><b><a href="https://github.com/shamelessl/max-chat-client">MAX Chat</a></b><br>Чат на React и Node.js. В тестах можно проследить, когда сервер забирает уведомление, сохраняет сообщение и подтверждает получение.</p>
    </td>
  </tr>
</table>

## Стек

<table>
  <tr>
    <td><b>Языки</b></td>
    <td><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Python.svg?variant=secondary&font=geist&logo=python&mode=dark"><img alt="Python" src="https://shieldcn.dev/badge/Python.svg?variant=secondary&font=geist&logo=python&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/TypeScript.svg?variant=secondary&font=geist&logo=typescript&mode=dark"><img alt="TypeScript" src="https://shieldcn.dev/badge/TypeScript.svg?variant=secondary&font=geist&logo=typescript&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Rust.svg?variant=secondary&font=geist&logo=rust&mode=dark"><img alt="Rust" src="https://shieldcn.dev/badge/Rust.svg?variant=secondary&font=geist&logo=rust&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Go.svg?variant=secondary&font=geist&logo=go&mode=dark"><img alt="Go" src="https://shieldcn.dev/badge/Go.svg?variant=secondary&font=geist&logo=go&mode=light"></picture></td>
  </tr>
  <tr>
    <td><b>Серверная часть</b></td>
    <td><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/FastAPI.svg?variant=secondary&font=geist&logo=fastapi&mode=dark"><img alt="FastAPI" src="https://shieldcn.dev/badge/FastAPI.svg?variant=secondary&font=geist&logo=fastapi&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Node.js.svg?variant=secondary&font=geist&logo=nodedotjs&mode=dark"><img alt="Node.js" src="https://shieldcn.dev/badge/Node.js.svg?variant=secondary&font=geist&logo=nodedotjs&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/NestJS.svg?variant=secondary&font=geist&logo=nestjs&mode=dark"><img alt="NestJS" src="https://shieldcn.dev/badge/NestJS.svg?variant=secondary&font=geist&logo=nestjs&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GraphQL.svg?variant=secondary&font=geist&logo=graphql&mode=dark"><img alt="GraphQL" src="https://shieldcn.dev/badge/GraphQL.svg?variant=secondary&font=geist&logo=graphql&mode=light"></picture></td>
  </tr>
  <tr>
    <td><b>Данные</b></td>
    <td><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/PostgreSQL.svg?variant=secondary&font=geist&logo=postgresql&mode=dark"><img alt="PostgreSQL" src="https://shieldcn.dev/badge/PostgreSQL.svg?variant=secondary&font=geist&logo=postgresql&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/SQLite.svg?variant=secondary&font=geist&logo=sqlite&mode=dark"><img alt="SQLite" src="https://shieldcn.dev/badge/SQLite.svg?variant=secondary&font=geist&logo=sqlite&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Prisma.svg?variant=secondary&font=geist&logo=prisma&mode=dark"><img alt="Prisma" src="https://shieldcn.dev/badge/Prisma.svg?variant=secondary&font=geist&logo=prisma&mode=light"></picture></td>
  </tr>
  <tr>
    <td><b>Интерфейсы</b></td>
    <td><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/React.svg?variant=secondary&font=geist&logo=react&mode=dark"><img alt="React" src="https://shieldcn.dev/badge/React.svg?variant=secondary&font=geist&logo=react&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Telegram%20Mini%20Apps.svg?variant=secondary&font=geist&logo=telegram&mode=dark"><img alt="Telegram Mini Apps" src="https://shieldcn.dev/badge/Telegram%20Mini%20Apps.svg?variant=secondary&font=geist&logo=telegram&mode=light"></picture></td>
  </tr>
  <tr>
    <td><b>Запуск</b></td>
    <td><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Docker.svg?variant=secondary&font=geist&logo=docker&mode=dark"><img alt="Docker" src="https://shieldcn.dev/badge/Docker.svg?variant=secondary&font=geist&logo=docker&mode=light"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Linux.svg?variant=secondary&font=geist&logo=linux&mode=dark"><img alt="Linux" src="https://shieldcn.dev/badge/Linux.svg?variant=secondary&font=geist&logo=linux&mode=light"></picture></td>
  </tr>
</table>
