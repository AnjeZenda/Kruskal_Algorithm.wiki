# Описание первой версии программы

***
## Изменения и планы на следующую версию
### Изменения с MVP версией
* Разработана часть приложения для связи всей логики программы с графическим интерфейсом
* Создано приложение решающее поставленную задачу и визуализирующее пошаговое решение
* Добавлены проверки на корректность файла и его формата при загрузке и сохранении графа
* Отображение весов рёбер
* Добавление иконки приложения
### Улучшения предстоящие в версии 2.0
* Поиск и устранение багов
* Добавление проверки корректности графа перед началом работы алгоритма (граф связный, нет отрицательных рёбер)
* Покрытие программы обработкой исключений

***
## Демонстрация работы программы
При запуске программы пользователя встречает тот же интерфейс, что был в MVP. Загрузим граф из файла на устройстве. При нажатии на кнопку "Upload Gpaph" пользователю предоставится проводник, где он может выбрать файл для загрузки.

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Graph%20uploading.png?raw=true" width="600">
</p>

После загрузки все вершины графа будут находится в одной точке, а так же появится сообщение, которое говорит о том, что загрузка прошла успешно. Для дальнейшей работы можно переместить вершины с помощью "Raplace Node".  

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Graph%20was%20uploaded.png?raw=true" width="600"><br>
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Nodes%20was%20replaced.png?raw=true" width="600">
</p>

После загрузки граф ещё можно редактировать добавляя/удаляя рёбра/вершины.  

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Added%20new%20nodes%20and%20edges.png?raw=true" width="600">
</p>

После создания/редактирования графа его можно сохранить. При нажатии кнопки "Save Graph" пользователя опять встречает проводник, в котором можно выбрать куда сохранить файл с графом и какое имя дать файлу. После сохранения в информационной строке появится сообщение, которое говорит о том, что сохранения=е прошло успешно

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/saving%20graph.png?raw=true" width="600"><br>
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Graph%20was%20saved.png?raw=true" width="600">
</p>

Начав работу алгоритма, программа блокирует доступ к другим кнопкам коме "Next Step" и "Restart", как и в MVP. После нажатия "Next Step" алгоритм проходит один шаг. Результатами шагов будет перекрашивание рёбер в соответствии с их попаданием или непопаданием в минимальное остовное дерево, а так же сообщение, информирующее что произошло на данном шаге.

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/First%20step.png?raw=true" width="600">
</p>

После нескольких шагов программа будет выглядеть следующим образом:

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/After%20some%20steps.png?raw=true" width="600">
</p>

При нахождении минимального остовного дерева следующий шаг выведет в информационное окно сообщение о завершении алгоритма, а все вершины графа и рёбра, выделенные зелёным, будут составлять искомое дерево.

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/Documentation_to_version_1.0/Images/Version%201.0/Algorithm%20ended.png?raw=true" width="600">
</p>
