<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/hero-dark.png">
  <img alt="Hello, I am Stepan, better known as shamelessl. Backend, Systems & AI Engineer building reliable services, desktop & browser automation, and low-latency network software." src="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/hero-light.png" width="100%">
</picture>

<a href="https://github.com/shamelessl"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GitHub.svg?variant=secondary&font=geist&logo=github&mode=dark"><img alt="GitHub" src="https://shieldcn.dev/badge/GitHub.svg?variant=secondary&font=geist&logo=github&mode=light"></picture></a>
<a href="https://github.com/shamelessl/engineering-samples"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Engineering%20Samples.svg?variant=secondary&font=geist&logo=python&mode=dark"><img alt="Engineering Samples" src="https://shieldcn.dev/badge/Engineering%20Samples.svg?variant=secondary&font=geist&logo=python&mode=light"></picture></a>
<a href="https://github.com/shamelessl/itsm-business-card"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GraphQL%20Service.svg?variant=secondary&font=geist&logo=graphql&mode=dark"><img alt="GraphQL Service" src="https://shieldcn.dev/badge/GraphQL%20Service.svg?variant=secondary&font=geist&logo=graphql&mode=light"></picture></a>
<a href="https://github.com/shamelessl/green-api-max-chat-test"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/GREEN-API%20Client.svg?variant=secondary&font=geist&logo=typescript&mode=dark"><img alt="GREEN-API Client" src="https://shieldcn.dev/badge/GREEN-API%20Client.svg?variant=secondary&font=geist&logo=typescript&mode=light"></picture></a>

</div>

Меня зовут Степан Кузьмин. Пишу сервисы на Python и TypeScript. Ещё занимаюсь приложениями под Windows и иногда восстанавливаю поведение программ по готовой сборке.

В CRM для отдела продаж у меня был такой вопрос. Если менеджер перезвонил, а клиент трубку не взял, можно убирать пропущенный звонок из очереди? Я оставил его там. Есть ещё один случай. Разговор начался **до** пропущенного, а закончился **после**. Если смотреть только на время окончания, получается, что клиенту уже перезвонили.

## Что можно проверить самому

| Случай | Где посмотреть |
| --- | --- |
| Два человека правят один заказ. Второй нажал «Сохранить» и получил конфликт. Где теперь его текст? | [Две вкладки Chromium, скриншот и тест](https://github.com/shamelessl/engineering-samples/tree/main/forms) |
| Поиск нашёл верный регламент, а модель дописала одно «не». Ссылка по-прежнему правильная. | [Пример с заявлением и проверка ответа](https://github.com/shamelessl/engineering-samples/tree/main/rag) |
| Сервис не дождался ответа по платежу. Деньги уже могли уйти. | [Сверка с провайдером и инструкция для дежурного](https://github.com/shamelessl/engineering-samples/tree/main/payments) |

Это небольшие примеры на тестовых данных. Собрал их в [engineering-samples](https://github.com/shamelessl/engineering-samples). В каждом можно поменять условие и посмотреть, что сломается.

## Мои проекты

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/artem-crm.png" alt="Карточка клиента в CRM отдела продаж">
      <p><b>CRM для отдела продаж модульных домов</b><br>Свёл заявки с сайта и Авито, переписку и звонки в одну карточку. Если после передачи клиента другой менеджер уже успел сделать запись, просто вернуть всё назад нельзя.</p>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/horus.png" alt="Интерфейс управления плоттером Хорус">
      <p><b>Хорус</b><br>Плоттер пишет ручкой в тетради. По фотографии определяю, как повёрнут лист. Отдельно проверяю, чтобы перо поднялось, даже если во время настройки закрыли вкладку.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/mcp-browser.png" alt="Браузер и панель управления доступом">
      <p><b>MCP Browser</b><br>Браузер для ИИ-агентов. Дорабатывал восстановление вкладок и обработку обрывов. Если связь пропала сразу после клика, агенту нужно сначала выяснить, принял ли сайт форму.</p>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/shamelessl/shamelessl/main/assets/studygram.png" alt="Расписание в мини-приложении для студентов">
      <p><b>Studygram</b><br>Придумал сервис для студентов и веду основную разработку. С чётностью недель вышло интересно. По старому расписанию оба способа расчёта совпали на всех 27 неделях, а в новом семестре разошлись в первый же день.</p>
    </td>
  </tr>
</table>

## Ещё два открытых проекта

[Визитка на NestJS, GraphQL и PostgreSQL](https://github.com/shamelessl/itsm-business-card). При первом запуске сервис добавляет стартовые данные. Проверяю, что после перезапуска ручные правки остаются на месте.

[Чат на React и Node.js](https://github.com/shamelessl/green-api-max-chat-test). Прототип для MAX через GREEN-API. В тестах можно проследить, когда сервер забирает уведомление, сохраняет сообщение в памяти и подтверждает получение.

<details>
<summary>Другие задачи, про которые могу рассказать</summary>

- В видеостудии Virex после сбоя загрузки обрезаю недописанный файл до последней подтверждённой позиции. Исходник не приходится загружать с самого начала.
- В INDUORA проверял, что при ошибке между списанием и приходом остатки на обоих складах остаются прежними. [Пример перемещения](https://github.com/shamelessl/engineering-samples/blob/main/inventory/transfer.md)
- Для OCR дообучал модель на 18 тысячах размеченных строк. Через сервис проходило около 60 тысяч страниц в месяц.
- При восстановлении клиентского приложения сравнивал заново скомпилированный Python с поставкой. У функции могут совпасть все байты инструкций, хотя обработчик исключения потерян. Поэтому отдельно сверял таблицы исключений.

</details>

<sub>Москва · РТУ МИРЭА · <a href="https://github.com/shamelessl">@shamelessl</a></sub>
