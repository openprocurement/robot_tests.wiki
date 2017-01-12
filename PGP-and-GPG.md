# PGP and GPG

- [Довідка](#Довідка)
  - [PGP, OpenPGP, GPG/GnuPG](#pgp-openpgp-gpggnupg)
  - [Public and secret keys](#public-and-secret-keys)
- [Як згенерувати новий ключ](#Як-згенерувати-новий-ключ)
- [Використання](#Використання)
  - [Як дізнатись Key ID](#Як-дізнатись-key-id)
  - [Експорт](#Експорт)
  - [Імпорт](#Імпорт)
  - [Як розшифрувати файл](#Як-розшифрувати-файл)
  - [Як зашифрувати файл](#Як-зашифрувати-файл)

## Довідка

### PGP, OpenPGP, GPG/GnuPG

**PGP** означає Pretty Good Privacy. Це назва оригінальної програми для роботи з шифрованими повідомленнями та цифровими підписами. Її формат передачі та обробки повідомлень ліг в основу стандарту OpenPGP. Зараз ця програма є платним комерційним рішенням, через що і непопулярна.

**OpenPGP** – стандарт RFC 4880, що описує способи шифрування інформації, її зберігання і передачі у шифрованому вигляді, а також способи створення та перевірки цифрових підписів. Під абревіатурою PGP переважно розуміють саме цей стандарт, а не вищезгадану програму, оскільки та є лише одною із багатьох реалізацій стандарту.

**GPG** – більш популярна free and open source програма, що реалізує стандарт OpenPGP. Є частиною пакету [GNU Privacy Guard](https://www.gnupg.org/) (GnuPG). Поширюється під ліцензією GPLv3+. Цитата:

> "It is a tool to provide digital encryption and signing services using the OpenPGP standard. GPG2 features complete key management and all bells and whistles you can expect from a decent OpenPGP implementation."

В цій інструкції буде використовуватись саме **GPG**, бажано – версії 2 (`gpg2`), але версія 1 (`gpg`) теж підійде.

### Public and secret keys

Зазвичай поняття **PGP key**, **OpenPGP key** і **GPG key** є тотожними. Відрізняється лише public key part і secret key part, а також формат подачі – текстовий (**ASCII armored**) і бінарний.

Публічний ключ PGP в форматі **armor** є текстовим файлом. Він має починатись з такого рядка:

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----
```

І закінчуватись таким:

```text
-----END PGP PUBLIC KEY BLOCK-----
```

Зазвичай їм приписують розширення `asc` або `txt`.

Також ключ може бути в бінарному вигляді (не текстовий, нечитабельний файл). Зазвичай їм приписують розширення `gpg`.

## Як згенерувати новий ключ

Якщо ключ у вас вже є, то переходьте до [використання](#Використання).

Усі команди виконуйте в консолі з правами звичайного користувача (без `sudo`).

Щоб почати генерацію, виконайте:

```text
gpg2 --full-gen-key
```

Або:

```text
gpg --gen-key
```

Програма задасть вам ряд запитань. Нижче подано приклади відповідей.

```text
Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
Your selection? 1
```

> 1

```text
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (2048) 4096
```

> 4096

```text
Requested keysize is 4096 bits
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 1y
```

Тут вписуєте термін дії в такому форматі: 0 == необмежений термін дії, 1 == 1 day, 1w == 1 week, 1m == 1 month, 1y == 1 year. Наприклад, один рік:

> 1y

```text
Key expires at 2017-12-01T00:00:00 UTC
Is this correct? (y/N) y
```

> y

```text
GnuPG needs to construct a user ID to identify your key.

Real name: John Doe
Email address: john.doe@example.invalid
Comment:
You selected this USER-ID:
    "John Doe <john.doe@example.invalid>"
```

Тут вписуєте ваше ім'я чи нікнейм або назву вашого майданчика, далі – адресу електронної пошти. Коментар можете залишити порожнім, або вписати, для чого цей ключ буде використовуватись.

```text
Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o
```

> o

Далі треба придумати і ввести пароль для ключа. Через деякий час з'явиться повідомлення про те, що ключ успішно згенеровано.

```text
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
gpg: key 0x385CB7AA82C9F5DF marked as ultimately trusted
gpg: directory '~/.gnupg/openpgp-revocs.d' created
gpg: revocation certificate stored as '~/.gnupg/openpgp-revocs.d/2BC75AC2330B2148D0196F49385CB7AA82C9F5DF.rev'
public and secret key created and signed.

gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   4  signed:   2  trust: 0-, 0q, 0n, 0m, 0f, 4u
gpg: depth: 1  valid:   2  signed:   0  trust: 0-, 0q, 0n, 2m, 0f, 0u
gpg: next trustdb check due at 2017-12-01
pub   rsa4096/82C9F5DF 2016-12-01 [S] [expires: 2017-12-01]
      Key fingerprint = 2BC7 5AC2 330B 2148 D019  6F49 385C B7AA 82C9 F5DF
uid                   [ultimate] John Doe <john.doe@example.invalid>
sub   rsa4096/10C6AD8F 2016-12-01 [] [expires: 2017-12-01]
```

В рядку `pub` після `rsa4096/` записано ID вашого ключа. Цей ID потрібен для здійснення [експорту](#Експорт), також його можна [дізнатись](#Як-дізнатись-key-id) пізніше.

## Використання

### Як дізнатись Key ID

```text
gpg2 --list-key
```

Ви побачите список всіх публічних ключів у вашій зв'язці.

### Експорт

Щоб експортувати ваш ключ, потрібно [знати його ID](#Як-дізнатись-key-id). Замість key ID також можна вказати адресу email, яку ви вказували при створенні ключа.

Для експорту виконайте наступну команду:

```text
gpg2 --export --armor --output john.doe@example.invalid_pub.asc 82C9F5DF
```

Тут `82C9F5DF` – ID вашого ключа, `john.doe@example.invalid_pub.asc` – ім'я файлу з результатом.

Цей файл буде містити ваш PGP public key.

### Імпорт

Щоб імпортувати чужий ключ, наприклад, `john.smith_pub.asc`, виконайте:

```shell
gpg2 --import john.smith_pub.asc
```

Ви побачите Key ID (після `pub   rsa4096/`), ім'я та адресу email і інші службові дані.

```text
Do you want to import this key? (y/N) y
```

> y

### Як розшифрувати файл

Для цієї дії не потрібно мати публічний ключ відправника.

```shell
gpg2 --decrypt message-for-me.txt.asc
```

Ви побачите вміст файлу.

### Як зашифрувати файл

Щоб зашифрувати файл, виконайте наступну команду:

```shell
$ gpg2 --armor --encrypt --recipient john.smith@example.invalid my-message.txt
...
It is NOT certain that the key belongs to the person named
in the user ID.  If you *really* know what you are doing,
you may answer the next question with yes.

Use this key anyway? (y/N) y
```

> y

Тут `john.smith@example.invalid` – адреса email, вказана в ключі отримувача файлу, або [key ID](#Як-дізнатись-key-id). Ви можете вказати кількох отримувачів, для цього додайте опцію `--recipient`/`-r` кілька разів.

Зашифрований файл буде мати таке ж ім'я, як оригінал, але з суфіксом `.asc`.
