# Tecnotoj AI Unlocker

Разблокировка AI-сервисов (ChatGPT, Claude, Gemini и др.) без VPN через файл `hosts`.

**Author:** Host Tecnotoj
**Maintainer:** Tecnotoj
**Platforms:** Windows • Linux • macOS

---

# 🚀 О проекте

**Tecnotoj AI Unlocker** — простой инструмент для разблокировки AI-сервисов через системный файл `hosts`, без VPN и дополнительных программ.

Проект создан **Host Tecnotoj** для быстрого восстановления доступа к AI-сервисам в странах, где они ограничены.

## Возможности

* Быстрая разблокировка AI сервисов
* Без VPN
* Автоматический backup hosts
* Без дубликатов
* Очистка DNS кеша
* Поддержка Windows / Linux / macOS

---

# 🔓 Поддерживаемые сервисы

## OpenAI / ChatGPT

* chatgpt.com
* ab.chatgpt.com
* webrtc.chatgpt.com
* tcr9i.chat.openai.com
* auth.openai.com
* platform.openai.com
* api.openai.com
* cdn.oaistatic.com
* files.oaiusercontent.com
* auth0.openai.com
* cdn.auth0.com

---

## Google AI (Gemini)

* gemini.google.com
* aistudio.google.com
* labs.google.com
* generativelanguage.googleapis.com
* aisandbox-pa.googleapis.com
* alkalimakersuite-pa.clients6.google.com
* aitestkitchen.withgoogle.com

---

## Microsoft Copilot

* copilot.microsoft.com
* sydney.bing.com
* edgeservices.bing.com

---

## Anthropic (Claude)

* claude.ai
* anthropic.com
* api.anthropic.com

---

## xAI (Grok)

* x.ai
* grok.com
* accounts.x.ai

---

## Streaming

* netflix.com
* spotify.com

---

# 📡 Получение актуального IP

Linux / macOS

```bash
nslookup chatgpt.com dns.comss.one
```

Пример:

```
Server: dns.comss.one
Address: 212.109.195.93#53

Non-authoritative answer:
Name: chatgpt.com
Address: 80.74.29.235
```

Скопируйте IP и используйте его при запуске скрипта.

---

# 🚀 Использование

Для изменения файла `hosts` нужны права администратора.

После выполнения скрипта перезапустите браузер.

---

# 🪟 Windows

Файл:

```
GF_Windows.bat
```

Запуск:

```bat
GF_Windows.bat
```

С указанием IP:

```bat
GF_Windows.bat 1.2.3.4
```

---

# 🐧 Linux

```bash
chmod +x GF_Linux.sh
sudo ./GF_Linux.sh
```

С указанием IP:

```bash
sudo ./GF_Linux.sh 1.2.3.4
```

---

# 🍎 macOS

```bash
chmod +x GF_MacOS.sh
sudo ./GF_MacOS.sh
```

С указанием IP:

```bash
sudo ./GF_MacOS.sh 1.2.3.4
```

---

# 🔍 Проверка DNS

Linux / macOS

```bash
getent hosts chatgpt.com
```

или

```bash
dig +short chatgpt.com
```

Windows

```bash
nslookup chatgpt.com
```

---

# 🔄 Откат изменений

Скрипт автоматически создаёт backup:

Windows

```
hosts.backup.YYYYMMDD_HHMMSS
```

Linux / macOS

```bash
sudo cp /etc/hosts.backup /etc/hosts
```

---

# ⚙️ Добавление доменов

Linux / macOS

Измените массив:

```
HOSTS
```

Windows

Измените:

```
HOSTS_LIST
```

---

# ⚠️ Примечания

* Используется файл hosts
* Некоторые приложения используют собственный DNS
* При необходимости добавляйте домены вручную

---

# 👨‍💻 Автор

**Host Tecnotoj**
GitHub: Tecnotoj

---

# ⭐ Поддержка

Если проект помог:

* Поставьте ⭐ на GitHub
* Сделайте Fork
* Поделитесь проектом

---

# 📄 License

Open Source — Free to use and modify

---

# Tecnotoj AI Unlocker

Разблокировка AI сервисов быстро и без VPN

**Created by Host Tecnotoj**
