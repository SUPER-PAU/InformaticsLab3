# Подготовка

Создал в VirtualBox 3 виртуальные машины на UBUNTU

<img width="334" height="282" alt="image" src="https://github.com/user-attachments/assets/022483c3-7a5f-4081-b981-aa484db06418" />


# Настройка

Обеспечил и проверил доступ в интернет для машины 1

<img width="1646" height="708" alt="image" src="https://github.com/user-attachments/assets/e164a121-154d-4b38-83ac-98663786dfb5" />

Теперь необходимо обеспечить связь между 1-й, 2-й и 3-й машинами. Настроил параметры адаптера на каждой машине - выбрал тип "сетевой мост"

<img width="614" height="293" alt="image" src="https://github.com/user-attachments/assets/b9d26144-16a2-4c03-ae04-3ce1039c4bbe" />


# Задание
Необходимо обеспечить сетевой доступ от машины 1 к машине 2.
Узнаю IP адреса на каждой машине

<img width="1907" height="1026" alt="image" src="https://github.com/user-attachments/assets/36fbf122-1162-4b1e-b96b-9555ad4fa78e" />

- для машины 1 - 192.168.0.109
- для машины 2 - 192.168.0.110
- для машины 3 - 192.168.0.108

Теперь проверю доступ от машины 1 к машине 2

<img width="886" height="637" alt="image" src="https://github.com/user-attachments/assets/54e76a53-1ddb-4a78-8ba2-8b7ce59a8d64" />

Далее необходимо выполнить пункты:

1. Организовать сетевой доступ из машины 1 в машину 2.
2. Организовать сетевой доступ из машины 1 в машину 3.
<img width="890" height="643" alt="image" src="https://github.com/user-attachments/assets/6647ed94-9a09-4ca8-a1d0-6e6f84d9e7f3" />

Оба ping сработали, соответственно доступ есть.

3. запретить доступ из машины 2 в машину 3.
<img width="671" height="25" alt="image" src="https://github.com/user-attachments/assets/aa9015e1-d985-4d60-a781-c89cc2ed76a4" />

теперь проверяем соединение из 2-й машины к 3-й.
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/6d0d16ee-02fb-4a7d-b930-0b74d2461906" />

у первой машины остался доступ к 3-й, а у 2-й - нет, но у 2-й машины остался доступ к 1-й. Задание выполнено.
