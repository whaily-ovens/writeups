# CTF & Lab Writeups

Разборы решённых задач по веб-безопасности и CTF — по мере обучения offensive security.
Каждый writeup сделан по единой структуре: **цель → разведка → пейлоад → почему работает → как защититься**.

## 🌐 Web

**SQL Injection**
- [SQL Injection — PortSwigger Web Security Academy](./web/sql-injection-portswigger.md)

**XSS**
- [DOM-based XSS через `location.search`](./web/dom-xss-location-search.md)

**Аутентификация**
- [Обход двухфакторной аутентификации (2FA simple bypass)](./web/2fa-simple-bypass.md)

**JWT**
- [JWT: обход через непроверяемую подпись](./web/jwt-auth-bypass-unverified-signature.md)
- [JWT: обход через `alg:none`](./web/jwt-auth-bypass-alg-none.md)

**SSRF**
- [SSRF с обходом фильтра через открытое перенаправление](./web/ssrf-filter-bypass-open-redirect.md)
- [SSRF с обходом белого списка (рассинхрон парсеров)](./web/ssrf-whitelist-filter-bypass.md)

## 🔐 Crypto
_в процессе_

## 🔎 Forensics
_в процессе_

---

🛠 **Инструменты:** Burp Suite, sqlmap, nmap, Wireshark, CyberChef
📚 **Площадки:** PortSwigger Web Security Academy, OverTheWire, TryHackMe
👤 [github.com/whaily-ovens](https://github.com/whaily-ovens) · Telegram [@whaily_ovens](https://t.me/whaily_ovens)
