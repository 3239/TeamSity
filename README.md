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

3. Сохраните необходимые шаги, запустите первую сборку master.
<img width="1847" height="523" alt="image" src="https://github.com/user-attachments/assets/e9fc7929-a530-4419-9948-361e9a491711" />

4. Поменяйте условия сборки: если сборка по ветке `master`, то должен происходит `mvn clean deploy`, иначе `mvn clean test`.
<img width="1851" height="766" alt="image" src="https://github.com/user-attachments/assets/948383af-7f92-4396-9caf-ed0176e42f56" />

5. Для deploy будет необходимо загрузить [settings.xml](./teamcity/settings.xml) в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.
<img width="744" height="207" alt="image" src="https://github.com/user-attachments/assets/0cca1c97-7593-48df-8ecd-414d6fb8114d" />

6. В pom.xml необходимо поменять ссылки на репозиторий и nexus.
<img width="1843" height="647" alt="image" src="https://github.com/user-attachments/assets/a6571d68-ffd7-4a18-904a-089ee343eebc" />

7. Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.
<img width="1845" height="542" alt="image" src="https://github.com/user-attachments/assets/ee7c7172-dd53-4ee5-aae1-324561a1a61a" />

8. Мигрируйте `build configuration` в репозиторий.
<img width="1834" height="847" alt="image" src="https://github.com/user-attachments/assets/14d9de88-7fd4-4373-9eeb-4d8137287239" />

9. Создайте отдельную ветку `feature/add_reply` в репозитории.
<img width="706" height="237" alt="image" src="https://github.com/user-attachments/assets/5342b07f-9230-474f-a20e-8686ec17bfb7" />

10. Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово `hunter`.
<img width="575" height="387" alt="image" src="https://github.com/user-attachments/assets/2c6ef231-94bd-4e8d-b3a9-00d37d9f2c9b" />

11. Дополните тест для нового метода на поиск слова `hunter` в новой реплике.
<img width="731" height="367" alt="image" src="https://github.com/user-attachments/assets/9352b175-ff43-49b1-b91e-209b695aa000" />

12. Сделайте push всех изменений в новую ветку репозитория.
<img width="872" height="487" alt="image" src="https://github.com/user-attachments/assets/21ccb667-86c3-441b-90dc-8c31b607d99c" />

13. Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.
<img width="1750" height="589" alt="image" src="https://github.com/user-attachments/assets/4155a038-7b70-452f-a716-59083fb9d918" />

14. Внесите изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`.
15. Убедитесь, что нет собранного артефакта в сборке по ветке `master`.
<img width="1788" height="365" alt="image" src="https://github.com/user-attachments/assets/7a008c8c-b69f-4c60-8ed8-b11ad7b2f399" />

16. Настройте конфигурацию так, чтобы она собирала `.jar` в артефакты сборки.
<img width="1427" height="808" alt="image" src="https://github.com/user-attachments/assets/f0bb345f-2b3c-44eb-87ee-f056dec16f0c" />

17. Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.
<img width="1848" height="644" alt="image" src="https://github.com/user-attachments/assets/063655ad-1051-4beb-8280-bdb4746194d0" />

<img width="1836" height="605" alt="image" src="https://github.com/user-attachments/assets/c3f90993-db10-4209-9be4-50e4f42784d0" />

18. Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.
19. https://github.com/3239/TeamSity_fork.git
