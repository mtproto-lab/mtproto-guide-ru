# Справочник по MTProto-прокси для Telegram

Практическая база знаний по диагностике, форматам ключей, выбору между IP и доменом и эксплуатации серверов `telemt`. Материалы собраны из реальной практики поддержки и не содержат публичных бесплатных ссылок `tg://proxy`.

> **Если нужен рабочий прокси прямо сейчас:** публичные списки из поиска обычно деградируют за 2–5 дней из-за перегрузки. Бесплатный 30-минутный тест без регистрации и привязки карты доступен в [@TitanTGProxy_bot](https://t.me/TitanTGProxy_bot?start=seed_gh_kb_top). Важно: аудио- и видеозвонки через любой MTProto-прокси не работают, это ограничение протокола Telegram.

## Быстрый поиск по проблеме

| Симптом | Вероятная причина | Раздел |
|---|---|---|
| Бесконечное «Подключение…» или «Обновление…» | Устаревший IP, сбой DNS или несоответствие `ee`-секрета | [Матрица неполадок](docs/01-troubleshooting-matrix.md) |
| Текст доходит, фото, видео и кружочки не грузятся | Потери пакетов, деградация TCP без BBR или перегруженный общий узел | [Матрица неполадок](docs/01-troubleshooting-matrix.md) |
| Работает по Wi-Fi, не работает с мобильной сети | Проблемы MTU/MSS у оператора или фильтрация домена из `server=` | [Матрица неполадок](docs/01-troubleshooting-matrix.md) |
| Сообщения идут, звонки не соединяются | Штатное разделение транспортов в Telegram | [Почему не работают звонки](docs/02-why-calls-do-not-work.md) |
| Ссылка из бесплатного списка перестала открываться | Квота узла, ротация порта или DNS-сбой домена | [Бесплатные списки и IP vs домен](docs/03-free-proxies-and-ip-vs-domain.md) |
| Клиент не подключается после вставки ключа в `telemt` | В конфиг вставлен клиентский `ee`-секрет вместо 32-hex ядра | [Форматы секретов classic, dd и ee](docs/04-secret-formats-classic-dd-ee.md) |
| После правки лимитов рвутся активные чаты | Использован `restart` контейнера вместо сигнала `SIGHUP` | [Эксплуатация telemt: лимиты и SIGHUP](docs/05-telemt-operations-limits-sighup.md) |

## Содержание справочника

1. [Матрица неполадок и диагностика по логам (`os error 110`, `handshake timeout`, `backoff>=4`)](docs/01-troubleshooting-matrix.md)
2. [Почему аудио- и видеозвонки не идут через MTProto-прокси](docs/02-why-calls-do-not-work.md)
3. [Почему бесплатные прокси живут 2–5 дней и чем голый IP лучше домена](docs/03-free-proxies-and-ip-vs-domain.md)
4. [Форматы секретов MTProto: `classic`, `dd` и Fake-TLS (`ee`)](docs/04-secret-formats-classic-dd-ee.md)
5. [Эксплуатация `telemt`: квоты, лимиты IP, `SIGHUP`, `client_mss` и TCP BBR](docs/05-telemt-operations-limits-sighup.md)
6. [Короткий FAQ](docs/06-faq.md)

## Инструменты в экосистеме

- [mtproto-proxy-checker](https://github.com/mtproto-lab/mtproto-proxy-checker) — консольная проверка `tg://proxy` (реальный Fake-TLS handshake, проверка релея Telegram DC, диагностика DNS)
- [fake-tls-secret-generator](https://github.com/mtproto-lab/fake-tls-secret-generator) — раздельная генерация ключей для `telemt` и клиентских `ee`-ссылок с проверкой домена-маски
- [telemt-docker](https://github.com/mtproto-lab/telemt-docker) — шаблон развёртывания `telemt` в Docker с базовыми лимитами и хост-настройками
- Расширенная документация по сетевому стеку: [titanproxy.tech/docs](https://titanproxy.tech/docs?utm_source=github&utm_medium=readme&utm_campaign=kb&utm_content=index)

---

Без обслуживания собственного VPS: 30-минутный тест на выделенной инфраструктуре доступен в [@TitanTGProxy_bot](https://t.me/TitanTGProxy_bot?start=seed_gh_kb_foot).
