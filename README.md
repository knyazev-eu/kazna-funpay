<p align="center">
  <a href="https://kazna.site/"><img src="assets/cover.png" width="100%" alt="KAZNA - автоматизация продаж на FunPay"></a>
</p>

<p align="center">
  <a href="https://kazna.site/download"><img width="144" src="assets/buttons/win.png" alt="Скачать для Windows" title="Скачать для Windows"></a>
  <a href="https://kazna.site/"><img width="144" src="assets/buttons/site.png" alt="Сайт" title="Сайт"></a>
  <a href="https://kazna.site/docs.html"><img width="144" src="assets/buttons/manual.png" alt="Документация" title="Документация"></a>
  <a href="https://kazna.site/plugins.html"><img width="144" src="assets/buttons/catalog.png" alt="Плагины" title="Плагины"></a>
</p>

<p align="center">
  <a href="#установка">Установка</a> &nbsp;·&nbsp;
  <a href="#плагины">Плагины</a> &nbsp;·&nbsp;
  <a href="#скриншоты">Скриншоты</a> &nbsp;·&nbsp;
  <a href="#аренда-steam">Аренда&nbsp;Steam</a> &nbsp;·&nbsp;
  <a href="#вопросы">Вопросы</a>
</p>

![Дашборд KAZNA с заказами, выручкой по плагинам и последними продажами](assets/dashboard.webp)

# KAZNA для автоматизации продаж на FunPay

[KAZNA (Казна)](https://kazna.site/) работает на Windows и объединяет заказы, лоты и чаты нескольких магазинов FunPay в одном окне. Для каждого магазина можно отдельно настроить автовыдачу после оплаты, автоответы и автоподнятие лотов.

Плагины работают на вашем компьютере. Если хотите выключать его на ночь, а заказы выдавать круглосуточно, подключите [свой VPS с Linux](https://kazna.site/docs-vps.html).

## Установка

1. [Скачайте KAZNA для Windows 10 или 11](https://kazna.site/download) и запустите установщик.
2. [Войдите через Telegram](https://kazna.site/docs-install.html). В разделе «Аккаунты» [добавьте магазин FunPay](https://kazna.site/docs-login.html).
3. Выберите магазин в шапке окна. Откройте «Плагины», настройте лоты по инструкции ниже и запустите нужный плагин.

## Плагины

Название открывает инструкцию по настройке. Описание и условия работы каждого плагина есть в [каталоге](https://kazna.site/plugins.html).

| Плагин | Что делает |
| :--- | :--- |
| <img src="assets/icons/steam-rental.webp" width="25" align="absmiddle" alt=""> [Steam Rental](https://kazna.site/docs-steam-rental.html) | Сдаёт аккаунты Steam в аренду и меняет пароль по окончании срока. |
| <img src="assets/icons/steamaccounts.webp" width="25" align="absmiddle" alt=""> [Steam AutoReg](https://kazna.site/docs-steam-autoreg.html) | Выдаёт аккаунты Steam для выбранной страны. |
| <img src="assets/icons/offline.webp" width="25" align="absmiddle" alt=""> [Offline Activator](https://kazna.site/docs-offline-activator.html) | Выдаёт офлайн-активации игр. |
| <img src="assets/icons/stars.webp" width="25" align="absmiddle" alt=""> [Auto Stars](https://kazna.site/docs-auto-stars.html) | Отправляет покупателю звёзды Telegram через Fragment. |
| <img src="assets/icons/autogift.webp" width="25" align="absmiddle" alt=""> [Gift Sender](https://kazna.site/docs-gift-sender.html) | Отправляет подарки в Telegram. |
| <img src="assets/icons/gift.webp" width="25" align="absmiddle" alt=""> [Gift Rental](https://kazna.site/docs-gift-rental.html) | Сдаёт коллекционные подарки Telegram в аренду. |
| <img src="assets/icons/discordboost.webp" width="25" align="absmiddle" alt=""> [Discord Boost](https://kazna.site/docs-discord-boost.html) | Применяет бусты к серверу Discord по приглашению. |
| <img src="assets/icons/smm.webp" width="25" align="absmiddle" alt=""> [SMM](https://kazna.site/docs-smm.html) | Передаёт оплаченные заказы в SMM-панель. |
| <img src="assets/icons/automation.webp" width="25" align="absmiddle" alt=""> [Responder](https://kazna.site/docs-responder.html) | Отвечает в чате по командам и ключевым словам. |
| <img src="assets/icons/ticket.webp" width="25" align="absmiddle" alt=""> [Ticket](https://kazna.site/docs-ticket.html) | Обращается в поддержку FunPay по неподтверждённым заказам. |

## Скриншоты

<details>
<summary><b>Чаты</b> · переписка и история покупок</summary>

![Заказы покупателя рядом с перепиской в чате FunPay](assets/chats.webp)

</details>

<details>
<summary><b>Лоты</b> · цены и наличие по категориям</summary>

![Управление лотами FunPay в KAZNA](assets/lots.webp)

</details>

<details>
<summary><b>Плагины</b> · настройки выбранного магазина</summary>

![Демонстрационный экран плагинов KAZNA](assets/plugins.webp)

</details>

<sub>На снимках показан демо-магазин. Список доступных плагинов есть в <a href="https://kazna.site/plugins.html">каталоге</a>.</sub>

## Аренда Steam

Допустим, у вас пять аккаунтов с одной игрой. В [Steam Rental](https://kazna.site/plugins/steam-rental.html) вы привязываете их к одному лоту и ставите один час за единицу товара.

| Что делает покупатель | Что происходит в KAZNA |
| :--- | :--- |
| Оплачивает три единицы | Свободный аккаунт закрепляется за покупателем на три часа. Данные для входа приходят в чат заказа. |
| Пишет `!код` | В чат приходит код Steam Guard. |
| Пишет `!продлить` | Если настроено продление, покупатель получает ссылку на оплату. Время добавляется к тому же аккаунту после оплаты. |

По окончании аренды плагин меняет пароль и возвращает аккаунт в выдачу. Для кодов Steam Guard и смены пароля нужен maFile.

<details>
<summary><b>Посмотреть настройку и активные аренды</b></summary>

**Аккаунты** · какие игры есть на каждом аккаунте и какие аккаунты свободны

![Список аккаунтов в Steam Rental](assets/steam-accounts.png)

**Лоты** · привязка игры, срока и аккаунтов

![Настройка лота для аренды Steam](assets/steam-lots.png)

**Аренды** · оставшееся время по заказам

![Активные заказы Steam Rental](assets/steam-rentals.png)

</details>

## Вопросы

**Как настроить автовыдачу на FunPay?**

Выберите [плагин под свой товар](#плагины) и привяжите к нему лот. Например, для аренды Steam укажите доступные аккаунты и срок, а для Telegram Stars подключите кошелёк и Fragment.

**Нужен ли FunPay Cardinal?**

KAZNA работает самостоятельно. На Windows достаточно установщика с [kazna.site](https://kazna.site/). Устанавливать Python или FunPay Cardinal не нужно. У KAZNA [свои плагины](https://kazna.site/plugins.html).

**Можно ли работать без VPS?**

Да, пока компьютер включён и KAZNA запущена. Чтобы выдача продолжалась круглосуточно, подключите сервер в разделе «VPS 24/7». Перед выключением проверьте, где запущен каждый плагин. [Как подключить VPS](https://kazna.site/docs-vps.html).

**Какой плагин выбрать для Telegram Stars и подарков?**

[Auto Stars](https://kazna.site/plugins/auto-stars.html) выдаёт звёзды, а [Gift Sender](https://kazna.site/plugins/gift-sender.html) отправляет подарки. У каждого плагина свои лоты. Для аренды коллекционных подарков есть отдельный [Gift Rental](https://kazna.site/plugins/gift-rental.html).

**Куда написать, если заказ не выдался?**

[Откройте поддержку в приложении](https://kazna.site/docs-help.html). Укажите название плагина, номер заказа и что произошло после оплаты. Не отправляйте пароли, Golden Key и файлы maFile.

---

[Сайт](https://kazna.site/) · [Документация](https://kazna.site/docs.html) · [Конфиденциальность](https://kazna.site/privacy.html)

Исходный код KAZNA закрыт. Актуальный установщик доступен на [официальном сайте](https://kazna.site/#download).
