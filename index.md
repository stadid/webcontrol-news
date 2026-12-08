[Главная страница Webcontrol](https://stadid.github.io/webcontrol/) | [Репозиторий GitHub](https://github.com/stadid/webcontrol/) | [Канал в Telegram](https://t.me/webcontrol_app) | [RSS](./feed.xml) | [🌐 Translate (Google)](https://stadid-github-io.translate.goog/webcontrol-news/?_x_tr_sl=ru&_x_tr_tl=en&_x_tr_hl=en)

**Архив по годам:** [2026](./2026.html) (46) • [2025](./2025.html) (24) • [2024](./2024.html) (85) • [2023](./2023.html) (49)

*Обновлено: 08.12.26 18:52 (МСК)*

---

### 2026-12-06

Важно! Особенности настройки адаптеров из проекта ebusd-adaper.eu при работе совместно с Webcontrol. (продолжение)

Начало https://t.me/webcontrol_app/295

Наиболее вероятной причиной такого поведения является несовместимость улучшенного протокола устаревшей версии ebusd 23.3 установленной в Webcontrol, с версией протокола, используемого в свежих прошивках адаптера.  

При использовании TCP соединения между ebusd и адаптером при использовании plain protocol важно обеспечить стабильность соединения и минимальные задержки (перейти с Wifi на Ethernet), иначе могут пойти ошибки обмена по шине. А лучше переключить адаптер в USB режим (USB serial).

[Открыть в Telegram](https://t.me/webcontrol_app/296)

---

### 2026-12-06

Важно! Особенности настройки адаптеров из проекта ebusd-adaper.eu при работе совместно с Webcontrol (начало).

Благодаря помощи подписчика Артема, удалось протестировать с Webcontrol адаптер, который предлагает сам создатель проекта ebusd, а именно модель Shield C5 с наиболее свежей на данный момент прошивкой (build 20261109). 

Как оказалось, при подключении адаптера через TCP и использовании “улучшенного протокола” (enhanced protocol) обмена между ebusd и микроконтроллером адаптера, обмен данными нестабилен, что выражается в частых ошибках чтения параметров устройств, неполном результате сканирования устройств по шине, причем само соединение по шине ebus стабильно (reconnects=0).

Решением проблемы в данном случае является переключение в настройках адаптера протокола обмена с “enhanced protocol” на “plain protocol” (обычный протокол) и изменение опций ebusd в Webcontrol c
-d ens:192.168.1.4:9999 на 
-d 192.168.1.4:9999
где 192.168.1.4 – адрес адаптера,
а 9999 – порт по умолчанию.

<img src="./images/295_AQAD9yVrGytisEh-.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/295)

---

### 2026-12-03

Все инструкции по настройке внешних сервисов "зашиты" в  Webcontrol и доступны без интернета.

В очередной раз, хочу обратить внимание, что все инструкции по настройке внешних сервисов (Telegram, NTFY, VPNKI, SMS)  в виде PDF файлов уже "зашиты" в Webcontrol и доступны без подключения к интернету. 

Инструкции весьма подробные с картинками и стрелочками )))))).
Очень прошу не пренебрегать их чтением, если  надо настроить подключение Webcontrol к тому или иному сервису.

<img src="./images/291_AQADriFrG61BiUh-.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/292_AQADryFrG61BiUh-.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/293_AQADsCFrG61BiUh-.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/294_AQADsSFrG61BiUh-.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/291)

---

### 2026-11-27

На reddit в разделе r/selfhosted вышел мой пост о Webcontrol.

https://www.reddit.com/r/selfhosted/s/KjbmKajUk3

Кто читает по английски, и кому интересно - можете заглянуть.

[Открыть в Telegram](https://t.me/webcontrol_app/290)

---

### 2026-11-26

Webcontrol как явление

Друзья! Никогда бы не подумал, что буду это писать, но, как бы это сказать: автор докатился))))

Из праздного любопытства, я взял всю историю новостных сообщений Telegram-канала Webcontrol и скормил нейросети от Яндекса и попросил сделать краткий анализ и обзор проекта. А потом вставил полученный текст в нейросеть от Гугл и попросил сделать свои выводы о тексте.

Как человеку, который все эти годы тянул проект и видел все изнутри - смотреть как идет анализ от ИИ мне было и весело, и увлекательно.

Если что - получился не технический обзор - а скорее нейрослопский слегка галлюциногенный эссе-панегирик всему проекту Webcontrol. 

И что самое страшное - со многими выводами ИИ я согласен.

А уж читать, или покрутить пальцем у виска - ваш выбор.

📎 **Вложение:** [Webcontrol_как_явление.pdf](./files/289_Webcontrol_как_явление.pdf)

[Открыть в Telegram](https://t.me/webcontrol_app/289)

---

### 2026-11-21

Автоматическая трансляция сообщений канала из Телеграм на Github pages.

Поскольку многим читать новости тут не очень удобно, то сделал автоматическую публикацию сообщений на Github pages (пока, вроде, доступны). Туда же перенес все сообщения с момента создания канала. 

Пока работает в экспериментальном режиме т.е. может глючить и не работать совсем. )))))

Вот адрес: https://stadid.github.io/webcontrol-news/

<img src="./images/288_AQADhiZrG7b7EEh9.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/288)

---

### 2026-11-20

Поддержите развитие Webcontrol оставив свой отзыв на Forumhose.

Прошу подписчиков (кто использует Webcontrol), если не сложно, оставить отзыв о Webcontrol на  Forumhose.  Таким образом, Вы поддержите развитие программы.  Ниже  адрес темы где, собственно, и началась история Webcontrol.  Отзывы можно оставлять там. 

https://www.forumhouse.ru/threads/417757/page-42

Спасибо!

[Открыть в Telegram](https://t.me/webcontrol_app/287)

---

### 2026-11-18

Недоступность сервиса vLink из-за кибератаки

Как следует из баннера на сайте. https://vaillant.com.ru  

Некоторые сервисы VG RUSSIA временно недоступны для пользователей. Ведутся технические работы. 

Вот прямая ссылка на документ:
https://vaillant.com.ru/upload/%D0%9F%D1%80%D0%B5%D1%81%D1%81-%D1%80%D0%B5%D0%BB%D0%B8%D0%B7%20%D0%BA%D0%B8%D0%B1%D0%B5%D1%80%D0%B0%D1%82%D0%B0%D0%BA%D0%B0.pdf

Вроде должны уже были починить.  

Комментировать не стану, но хочу выразить свое личное мнение, что делать в текущих условиях ставку на облачные сервисы, при наличии локально работающих альтернатив как минимум легкомысленно.

<img src="./images/286_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/286)

---

### 2026-11-16

Доступен образ Webcontrol для запуска в различных средах виртуализации

https://github.com/stadid/webcontrol/releases/download/v2026.11.14_VM_image/Webcontrol_VM_image.zip

Архив по ссылке содержит образ  в формате *.ova для импорта и запуска в доступной среде виртуализации (VirtualBox, Proxmox и т.д.). После запуска ВМ, веб-интерфейс программы будет доступен на 80-м порту (http). По умолчанию Webcontrol настроен на автоматическое получение IP адреса (DHCP). 

Поскольку по умолчанию Webcontrol настроен на использование USB EBUS адаптера, непосредственно подключаемого к ПК с Webcontrol и определяемого как /dev/ttyUSB0, то при использовании USB EBUS адаптера необходимо обеспечить видимость данного адаптера внутри виртуальной машины и изменить имя устройства в параметрах EBUSD, если это требуется. Также можно использовать ЛЮБОЙ ДРУГОЙ EBUS адаптер совместимый с EBUSD версии 23.3, изменив тип используемого адаптера в настройках EBUSD через веб-интерфейс Webcontrol.

<img src="./images/285_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/285)

---

### 2026-11-14

Обновление Webcontrol до версии 2026.11.14

Для 700-х регуляторов на страницу "Состояние" добавлено отображение напоминания о техобслуживании (настраивается в регуляторе в разделе "Уровень специалиста" - "Сервисная информация" - "Дата техобслуживания"). 

Также добавлена настройка для данного напоминания, включая отправку сообщений через Telegram и NTFY.

Как будет возможность - добавлю такую же опцию для 720-го.

<img src="./images/281_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/282_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/283_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/284_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/281)

---

### 2026-10-11

Сервисы VPNKI.ru временно недоступны.

В связи с авариями в дата-центрах Яндекс, серверы VPNKI временно недоступны. К сожалению, восстановить работоспособность нашей системы на другой площадке затруднительно из-за технических особенностей.
Восстановление работы VPNKI зависит от устранения аварии на площадках Яндекса.


Для тех кто пользуется их услугами в связке с Webcontrol это означает кирдык удаленому доступу и уведомлениям через их NTFY.

Как альтернатива - попробуйте настроить NTFY через ntfy.sh - у кого более или менее стабильно он работает.

Также призываю всех настроить передачу параметров на narodmon.ru - это бесплатно и позволяет мониторить хотя бы температуру помещения. Инструкции по настройке у меня пока нет.  Но если будут силы - сделаю. 

Не забывайте про СМС уведомления. Лучше настроить, т.к. чем больше способов получить извещения от системы тем спокойнее.

Пользователям, у которых  старые версии без всех новых способов уведомления - устанавливайте новую версию из образа.
Потом ставьте самое последнее обновление из  zip файла. 
Лицензионные ключи я вам предоставлю бесплатно. 

Присылайте идентификаторы для лицензионного ключа в личку (для тех, с кем общался напрямую), или в сообщения каналу.

[Открыть в Telegram](https://t.me/webcontrol_app/280)

---

### 2026-10-05

Чем Webcontrol отличается от связки Home Assistant (HA) + EBUSD

Мне кажется, что стоит внести ясность в этот вопрос, чтобы правильно понять круг задач, которые решает HA и Webcontrol. И то и другое построено на основе EBUSD, так в чем разница?

Итак, HA – это больше про интеграцию системы отопления в свой “умный дом” или мониторинг параметров системы отопления. Управление отопительными системами на основе регуляторов Vaillant не комплексное (просто чтение /запись одного или небольшого кол-ва параметров).   Доступно подготовленным пользователям, т.к. требует настройки HA/EBUSD и понимания как работает управление оборудованием Vaillant.

Webcontrol – полностью готовое решения ориентированное на конечных пользователей. Т.е. купил рекомендуемый мини-ПК и адаптер, залил “прошивку” (установочный образ), настройка понятная и примитивная (надо поставить несколько галочек). Есть подробное описание производимых настроек. Я всегда писал, что Webcontrol изначально создавался как замена родной системы управления, только полностью находящейся под контролем пользователя. У Webcontrol своя конфигурация EBUSD, управление регулятором комплексное (т.е. перед изменением параметров регулятора производится анализ его состояния). У Webcontrol практически отсутствует интеграция с “умным домом”, т.к. для этого уже существует HA. 

Как показала практика, можно использовать и Webcontrol и HA одновременно, [подключив их к одной системе отопления](https://t.me/webcontrol_app/268).

[Открыть в Telegram](https://t.me/webcontrol_app/279)

---

### 2026-09-12

На Aliexpress появились ebus адаптеры из проекта EBUSD
https://adapter.ebusd.eu/index.en.html

Ниже ссылки на карточки товара: 

eBUS Adapter Stick C6
https://aliexpress.ru/item/1005010435831535.html?sku_id=12000052397914140

eBUS adapter Shield C6
https://aliexpress.ru/item/1005011868010866.html

Это поколение имеет на борту esp c wifi и опционально к некоторым можно подключить Ethernet. По большей части такая сложная конструкция адаптера служит двум целям:

- физически отвязать адаптер от мини-пк с ebusd, сохраняя стабильность обмена по шине.

- следующий шаг на пути проекта к micro-ebusd

Как лично мне кажется проект ebusd сдвигается в сторону micro-ebusd с привязкой к облаку и платной подпиской на micro-ebusd (см. https://token.ebusd.eu/).

[Открыть в Telegram](https://t.me/webcontrol_app/278)

---

### 2026-08-09

(Продолжение)
В Webcontrol это приводит к тому, что температура зоны отображается как 0.0 (см. скриншот). Однако в процессе моих исследований по взаимодействию между VR91 и VRC700 мне удалось найти адреса регистров, из которых данные температуры можно читать напрямую.  Но включение прямого вывода показаний из VRC700 в Webcontrol также не дало результата (также видно из скриншота). Видимо, данные датчика не только не попадают в управляющий алгоритм, но и блокируются программно на более низком уровне.  

Как мне видится, сделано это до безобразия просто. Два контакта в соединителе, о котором я говорил выше, отведены под шину EBUS, а третий контакт - сигнальный, говорит регулятору о том, что он установлен в котел.

В рамках Webcontrol было бы здорово определять, что регулятор установлен в котел, чтобы выводить соответствующее сообщение вместо “0.0”, но такого регистра в сообществе EBUSD никто не искал (по крайней мере, я не нашел упоминаний). Можно это сделать по косвенным признакам, но это не 100% надежно, и я не сторонник таких “костылей”.

[Открыть в Telegram](https://t.me/webcontrol_app/277)

---

### 2026-08-09

Особенности отображения температур в Webcontrol в случае если регулятор 700 серии установлен в котле.

Пополняем копилку знаний по работе Webcontrol с разными конфигурациями отопительных систем. 

Не так давно у Webcontrol появился новый пользователь с редко встречающейся конфигурацией системы – у него регулятор 700-й серии установлен (штатно) прямо в котел. Некоторые модели теплогенераторов предыдущих поколений это позволяют – у них предусмотрена заглушка на передней панели под регулятор, а в комплекте 700-го регулятора идет специальный трех-штыревой соединитель для подключения регулятора к плате котла. Покопался у себя в закромах и даже нашел его чтобы проиллюстрировать этот пост.

Если регулятор установлен в котел, то его внутренний датчик температуры аппаратно отключается и данные температуры не используются для расчета температуры соответствующего контура, даже если регулятор привязан к одной из зон. Учитывается только уличная температура.

<img src="./images/274_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/275_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;"><img src="./images/276_export.jpg" alt="Изображение к посту" onclick="openTgLightbox(this.src)" title="Нажмите для увеличения" style="max-height: 220px; max-width: 100%; width: auto; height: auto; border-radius: 6px; margin: 0 8px 8px 0; border: 1px solid #d0d7de; cursor: zoom-in;">

[Открыть в Telegram](https://t.me/webcontrol_app/274)

---

**Архив по годам:** [2026](./2026.html) (46) • [2025](./2025.html) (24) • [2024](./2024.html) (85) • [2023](./2023.html) (49)


<div id="tg-lightbox" onclick="closeTgLightbox()" style="display:none; position:fixed; z-index:9999; left:0; top:0; width:100%; height:100%; background:rgba(0,0,0,0.85); align-items:center; justify-content:center; cursor:zoom-out; padding:20px; box-sizing:border-box;">
  <span style="position:fixed; top:16px; right:24px; color:#fff; font-size:32px; font-weight:bold; cursor:pointer; user-select:none;">&times;</span>
  <img id="tg-lightbox-img" src="" alt="Полный размер" style="max-width:95vw; max-height:92vh; border-radius:6px; box-shadow:0 4px 24px rgba(0,0,0,0.6); cursor:default;" onclick="event.stopPropagation()">
</div>
<script>
function openTgLightbox(src) {
  var lb = document.getElementById('tg-lightbox');
  document.getElementById('tg-lightbox-img').src = src;
  lb.style.display = 'flex';
}
function closeTgLightbox() {
  document.getElementById('tg-lightbox').style.display = 'none';
}
document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') closeTgLightbox();
});
</script>
