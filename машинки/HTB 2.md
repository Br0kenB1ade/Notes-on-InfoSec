### Общая информация
- Машина: CodePartTwo
- Платформа: Linux
- Сложность: Easy
- IP машины: 10.10.11.82
- Локальный IP: 10.10.14.135
### Шаг 1. Разведка

<span style="color:blue">TCP-сканирование</span>
`nmap -sC -sV 10.10.11.82`

Выявлен порт 22 (SSH), без видимых уязвимостей
Найден открытый порт 8000 (Gunicorn)

<span style="color:blue">UDP-сканирование найденного порта</span>
`sudo nmap -sU -p 22 10.10.11.82`

Порт закрыт


<span style="color:blue">UDP-сканирование</span>
`sudo nmap -sU 10.10.11.87`

53/udp   open|filtered domain
3703/udp open|filtered adobeserver-3

<span style="color:blue">Curl запрос на 8000 порт</span>

