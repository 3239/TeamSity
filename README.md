# TeamSity

## Подготовка к выполнению
1. В Yandex Cloud создайте новый инстанс (4CPU4RAM) на основе образа `jetbrains/teamcity-server`.
2. Дождитесь запуска teamcity, выполните первоначальную настройку.
<img width="1096" height="463" alt="image" src="https://github.com/user-attachments/assets/93e1df78-4a6b-4d1a-a83b-1758d55cd4b2" />

3. Создайте ещё один инстанс (2CPU4RAM) на основе образа `jetbrains/teamcity-agent`. Пропишите к нему переменную окружения `SERVER_URL: "http://<teamcity_url>:8111"`.
<img width="1455" height="223" alt="image" src="https://github.com/user-attachments/assets/1a0466b4-99be-47a0-a1cf-4b917209b98f" />

4. Авторизуйте агент.
5. Сделайте fork [репозитория](https://github.com/aragastmatb/example-teamcity).
<img width="1844" height="476" alt="image" src="https://github.com/user-attachments/assets/4291fa5a-ef82-46c6-81b2-047e54d56ba9" />

6. Создайте VM (2CPU4RAM) и запустите [playbook](./infrastructure).
<img width="1127" height="565" alt="image" src="https://github.com/user-attachments/assets/735edc8f-3463-4a41-892b-57da35c7dced" />


## Основная часть

1. Создайте новый проект в teamcity на основе fork.
<img width="962" height="785" alt="image" src="https://github.com/user-attachments/assets/641c4831-bb6b-4364-8be7-1b7a8744245e" />

2. Сделайте autodetect конфигурации.
<img width="1811" height="618" alt="image" src="https://github.com/user-attachments/assets/3314f0c2-c102-46bd-980e-6b424eee2daa" />

4. Сохраните необходимые шаги, запустите первую сборку master.
<img width="1847" height="523" alt="image" src="https://github.com/user-attachments/assets/e9fc7929-a530-4419-9948-361e9a491711" />

6. Поменяйте условия сборки: если сборка по ветке `master`, то должен происходит `mvn clean deploy`, иначе `mvn clean test`.
7. Для deploy будет необходимо загрузить [settings.xml](./teamcity/settings.xml) в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.
8. В pom.xml необходимо поменять ссылки на репозиторий и nexus.
9. Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.
10. Мигрируйте `build configuration` в репозиторий.
11. Создайте отдельную ветку `feature/add_reply` в репозитории.
12. Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово `hunter`.
13. Дополните тест для нового метода на поиск слова `hunter` в новой реплике.
14. Сделайте push всех изменений в новую ветку репозитория.
15. Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.
16. Внесите изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`.
17. Убедитесь, что нет собранного артефакта в сборке по ветке `master`.
18. Настройте конфигурацию так, чтобы она собирала `.jar` в артефакты сборки.
19. Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.
20. Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.
21. В ответе пришлите ссылку на репозиторий.
