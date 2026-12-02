# Dormitory Booking System

Жатқаханаға мұқтаж студенттерге орын іздеу, өтінім беру және оның статусын бақылау үрдісін автоматтандыруға арналған веб-қосымша[cite: 1, 2]. Жүйе студенттер пен коменданттардың жұмысын жеңілдетеді[cite: 1, 2].

## Мақсаты
Студенттерді жатақхана орындарымен қамту және өтінімдерді өңдеу процесін толығымен цифрландыру[cite: 1, 2].

## Пайдаланушылар
* Студент[cite: 1, 2]
* Комендант[cite: 1, 2]

## Талаптар
1. Студент жүйеге тіркеліп, жеке кабинетке кіре алады[cite: 1, 2].
2. Студент бос орындар мен бөлмелер тізімін қарай алады[cite: 1, 2].
3. Студент орналасуға өтінім беріп, қажетті құжаттарды жүктей алады[cite: 1, 2].
4. Студент өтінімінің статусын қадағалай алады[cite: 1, 2].
5. Комендант келіп түскен өтінімдер тізімін көре алады[cite: 1, 2].
6. Комендант студенттің өтінімін растайды немесе кері қайтарады[cite: 1, 2].
7. Жүйе бос орындар санын автоматты түрде жаңартып отырады[cite: 1, 2].

## Құжаттама
* [Activity: өтінім беру](docs/analysis/activity-submit-application.png)[cite: 2]
* [Sequence: өтінім беру](docs/analysis/sequence-submit-application.png)[cite: 2]

## Интерфейс

- Навигация диаграммасы: [docs/ui/navigation.png](docs/ui/navigation.png)
- Экран макеттері: [01-login](docs/ui/screens/01-login.png), [02-home](docs/ui/screens/02-home.png), [03-exhibitions](docs/ui/screens/03-exhibitions.png), [04-booking-form](docs/ui/screens/04-booking-form.png), [05-error](docs/ui/screens/05-error.png), [06-profile](docs/ui/screens/06-profile.png)
- Интерфейсті бағалау: [docs/ui/evaluation.md](docs/ui/evaluation.md)

### Түстер (5 түс)

| Түс | Код | Қайда қолданылады |
|-----|-----|-------------------|
| Көк | #1F3A5F | тақырып, батырмалар, мәтін |
| Сұр | #EEF1F5 | фон |
| Сары | #F2B01E | status = pending |
| Жасыл | #2E9E5B | status = approved |
| Қызыл | #D64545 | status = rejected, қате хабарламасы |

### Сәйкестік кестесі

| Экран | Талап | Кесте | Бағандар |
|-------|-------|-------|----------|
| 01 Кіру | Т1 | visitors | email |
| 02 Басты бет | Т2 | — | — |
| 03 Көрмелер тізімі | Т3 | exhibitions | id, title, hall, price |
| 04 Брондау формасы | Т4 | bookings | exhibition_id, visit_date, tickets_count, visit_type, status |
| 05 Қате экраны | Т5 | bookings, visitors | email, visit_date, tickets_count |
| 06 Профиль | Т6 | bookings | exhibition_id, visit_date, tickets_count, status |
