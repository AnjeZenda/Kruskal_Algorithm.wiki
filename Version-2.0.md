# Описание финальной версии программы

***
## Внесённые изменения
* Проверка корректности графа перед началом работы алгоритма
* Проверка корректности размера ребра при вводе
* Программа покрыта обработчиками исключений
* Устранены баги, найденные в процессе тестирования (некорректная очистка информационной строке)
* Добавлен новый функционал (шаг алгоритма назад, вывод веса дерева на данном шаге, распределение вершин по зоне отрисовки при загрузке графа)

***
## Демонстрация работы улучшенной программы
*Основной функционал программы сохранился с первой версии. Продемонстрируем работу компонентов, подвергшихся изменениям.* 
Теперь при создании ребра проверяется корректность вводимого размера. При некорректных данный невозможно создать ребро.

<p align="center">
<img src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/b502bd1408a1a50464d3d4be3d3d4c8c2b49b634/Images/Version%202.0/not%20a%20number.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/b502bd1408a1a50464d3d4be3d3d4c8c2b49b634/Images/Version%202.0/negative%20weight.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/b502bd1408a1a50464d3d4be3d3d4c8c2b49b634/Images/Version%202.0/normal%20weight.png" width="400">
</p>  

При загрузке графа из файла идёт проверка корректности формата записи графа в файле. При некорректной записи выводится соответствующее окно ошибки и рабочая зона очищается после закрытия этого окна. Ниже приведены примеры тестирования файла при разных нарушениях формата. Исключение на первом изображении так же выбрасывается при неверном формате файла для записи графа.
<p align="center">
<img src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/Incorrect%20file.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/bad%20graph%20size.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/loops%20in%20the%20graph.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/negative%20egde.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/characters%20in%20the%20graph%20entry.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/empty%20string.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/asymmetric%20matrix.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/missing%20edge.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/correct%20format.png" width="400">
</p>  

Как можно было заметить на последнем изображении, при корректном формате файла, граф загрузился корректно. Так же при загрузке графа вершины распределяются по области отрисовки не накладываясь полностью друг на друга. Из-за ограниченных размеров области отрисовки максимальное допустимое число вершин графа для загрузки 100. При загрузке графа с большим количеством вершин будет вызвано исключение, как на изображениях выше.  
Теперь можно заметить вес дерева в правом верхнем углу зоны изображения графа. Этот вес изменяется с каждым шагом алгоритма, представляя самбой вес дерева с включенными (зелёными) рёбрами на данном шаге. Так же была добавлена функция возвращения на предыдущий шаг.

<p align="center">
<img src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/some%20steps.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/steps%20back.png" width="400">
<img  src="https://raw.githubusercontent.com/AnjeZenda/Kruskal_Algorithm/4398f862528c7586bf621cb117f8f2fd4815a425/Images/Version%202.0/algorithm%20ended.png" width="400">
</p>  