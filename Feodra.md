# Скачивание образа и тд и тп, начальные этапы

// TODO бла бла бла

# Ответ: 42

Версия ```Fedora 42``` - последняя версия дистрибутива, обновиться до которой можно относительно беспрепятственно. При попытке обновиться до ```Fedora 43``` возникают проблемы, связанные с блокировкой некоторых ресурсов, необходимых для апгрейда, в частности:

```bash
[302/473] mozilla-openh264-0:2.5.1-1.fc42.x86_64                                                                                  100% | 593.0   B/s | 986.0   B |  00m02s
>>> Status code: 403 for http://ciscobinary.openh264.org/mozilla-openh264-2.5.1-1.fc42.x86_64.rpm (IP: 52.85.49.39) - http://ciscobinary.openh264.org/mozilla-openh264-2.5
>>> Status code: 403 for http://ciscobinary.openh264.org/mozilla-openh264-2.5.1-1.fc42.x86_64.rpm (IP: 52.85.49.39) - http://ciscobinary.openh264.org/mozilla-openh264-2.5
>>> Status code: 403 for http://ciscobinary.openh264.org/mozilla-openh264-2.5.1-1.fc42.x86_64.rpm (IP: 52.85.49.39) - http://ciscobinary.openh264.org/mozilla-openh264-2.5
>>> Status code: 403 for http://ciscobinary.openh264.org/mozilla-openh264-2.5.1-1.fc42.x86_64.rpm (IP: 52.85.49.39) - http://ciscobinary.openh264.org/mozilla-openh264-2.5
>>> No more mirrors to try - All mirrors were already tried without success

``` 

Cisco, на чьих серверах базируется openh264, заблокировали эти сервера для пользователей из России и некоторых других регионов. Итак, чтобы обновиться есть два варианта:
1) обойти блокировку Cisco и подгрузить недоступные пакеты
2) использовать "заглушки" или другие пакеты, схожие по функционалу, т.е. взаимозаменяемые по сути

// TODO обосновать выбор варианта 1 и тд и тп, почему для этого варианта нужен vpn а не запрет и просто немного теории

# 1. Начало пути: установка zapret

// TODO 

# 2. Установка warp

// TODO что такое warp, зачем оно было надо и причем тут zapret

```bash
# 1. Импортируем новый ключ (удалять старый не нужно - его нет)
sudo rpm --import https://pkg.cloudflareclient.com/pubkey.gpg

# 2. Добавляем репозиторий
curl -fsSl https://pkg.cloudflareclient.com/cloudflare-warp-ascii.repo | sudo tee /etc/yum.repos.d/cloudflare-warp.repo

# 3. Обновляем список пакетов (в Fedora используем dnf)
sudo dnf update

# 4. Подрубаем zapret, так как иначе не загрузится warp

# 5. Устанавливаем WARP
sudo dnf install cloudflare-warp

# 6. Регистрируем и подключаем
sudo warp-cli registration new
sudo warp-cli connect
```

```bash
 warp-cli disconnect # отключиться
```