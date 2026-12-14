
1) Скрипты для работы с библиотекой Lichess

2) Как запустить
pip install lichess
python Script_profile_data
python Script_rating_history

3) Как проверить, что работает (пример команды/пример результата)
Для Script_profile_data
{'id': 'lordgcc', 'username': 'lordgcc', 'perfs': {'bullet': {'games': 0, 'rating': 1500, 'rd': 500, 'prog': 0, 'prov': True}, 'blitz': {'games': 502, 'rating': 1092, 'rd': 45, 'prog': -30}, 'rapid': {'games': 5, 'rating': 1421, 'rd': 169, 'prog': 0, 'prov': True}, 'classical': {'games': 2, 'rating': 1073, 'rd': 241, 'prog': 0, 'prov': True}, 'correspondence': {'games': 0, 'rating': 1500, 'rd': 500, 'prog': 0, 'prov': True}, 'storm': {'runs': 2, 'score': 8}, 'racer': {'runs': 2, 'score': 29}}, 'createdAt': 1791639547216, 'seenAt': 1797199444406, 'playTime': {'total': 235059, 'tv': 0}, 'url': 'https://lichess.org/@/lordgcc', 'count': {'all': 510, 'rated': 510, 'draw': 7, 'loss': 247, 'win': 256, 'bookmark': 0, 'playing': 0, 'import': 0, 'me': 0}}

Для Script_rating_history
С выводом данных не разорабрался



4) Что я сделал(а) в этом уроке
Создал новый проект под шахматное направление. Добавил виртуальное окружение. Обновил python. Добавил библиотеку lichess. Добавил 2 скрипта работающих с ней. Добавил репозиторий на github.  Запушил

5) Что было сложным / что понял(а)
Сложно разобраться, что именно комитил, «через  add .». Сейчас вижу, что какая то не верная инфа получилась. Был уверен, что при команде git commit -m «текст» — это автоматически попадает readme. Не понятно, как исправить сейчас все это. Также не понял удалить файл из git.
Кейс: 
удалил файл library, сделал git commit add .
при пуше удаленный файл оказался в github

6) История коммитов
Add library
Add Script_profile_data
Add Script_history
Delete library

