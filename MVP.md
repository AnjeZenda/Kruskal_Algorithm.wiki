# Описание прототипа программы
***
## Графический интерфейс
В начале пользователя встречает окно программы с пустой рабочей зоной и доступными кнопками редактирования/сохранения графа  

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Start%20screen.png" width="600">
</p>

При нажатии на любую из кнопок редактирования, программа переходит в соответствующее состояние. Например при нажатии "Add Node" программа перейдёт в режим создания вершин, о чём будет свидетельствовать надпись на панелью с кнопками, и при нажатии на пустое место рабочей области там создастся вершина.  

<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Add%20Node.jpg" width="600">  
</p>

В режиме создания рёбер, программа будет их создавать, если пользователь нажмёт на две вершины, которые будет соединять ребро. Ребро не связанное с двумя вершинами создаваться не будет.  

<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Add%20Edge.jpg" width="600"><br>  
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Edge%20Added.jpg" width="600">  
</p>

В режимах удаления объектов пользователь нажимает на объект соответствующий выбранному режиму и данный объект удаляется. При удалении вершины, все инцидентные ей рёбра тоже удаляются.  
Пример удаления ребра  

<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Before%20Removing%20Edge.jpg?raw=true" width="600"><br>  
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/After%20Removimg%20Edge.jpg?raw=true" width="600">  
</p>

Пример удаления вершины  
  
<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/After%20Removimg%20Edge.jpg?raw=true" width="600"><br> 
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/After%20Removing%20Node.jpg?raw=true" width="600">  
</p>

Нажав на кнопку "Replace Node", пользователь переходит в режим перемещения вершин. В этом режиме он может нажать на вершину, а затем на точку, в которую хочет перенести эту вершину, и вершина переместится туда вместе со всеми инцидентными ей рёбрами.  

<p align="center">  
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Before%20Node%20Replacing.jpg?raw=true" width="600"><br>
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/After%20Node%20Replacing.jpg?raw=true" width="600">  
</p>

При нажатии на кнопку "Run Algorithm" программа переходит в режим визуализации алгоритма и блокирует кнопки редактирования/сохранения графа.  
  
<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Run%20Algorithm.jpg?raw=true" width="600">  
</p>  

При нажатии кнопки "Next Step" в информационном окне выводится сообщение "Next Step!", что будет заменено на сообщение с информацией о проделанном шаге алгоритма.  
  
<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Next%20Step.jpg?raw=true" width="600">  
</p>

После нажатия кнопки "Restart" программа возвращается в своё начальное состояние.  

<p align="center">
<img  src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Screen/Start%20screen.png" width="600">
</p>

***
## Работа алгоритма
Класс реализующий алгоритм Краскала принимает объект типа Graph. Далее при вызове метода makeStep() алгоритм реализуется на один шаг, а сам метод возвращает информацию о том, что произошло на этом шаге.  
  
<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Algorithm/Graph%20Scheme.jpg?raw=true" width="400"><br>
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Algorithm/Work%20of%20algorithm.jpg?raw=true" width="400">  
</p>

***
## Считывание графа с файла и запись графа в файл
Реализовано два класса считывания/записи графа один в каждом содержатся по основной функции read/write соответственно. Обе функции принимают имя файла и объект типа GraphBuilder. Продемонстрировать работу можно сначала считав граф из файла, а затем его же записать в другой файл (file.txt - исходный файл, file1.txt - файл, куда записывается построенный граф).  

<p align="center">
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Read%20and%20Write/File%20To%20Read.png?raw=true" width="200"> 
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Read%20and%20Write/Graph%20From%20File.png?raw=true" width="400">  
<img src="https://github.com/AnjeZenda/Kruskal_Algorithm/blob/main/Images/MVP/Read%20and%20Write/File%20After%20Writing.png?raw=true" width="200">  
</p>

***
## План на следующую версию
В дальнейшем планируется реализовать связь экрана приложения с выполнением алгоритма и считыванием/сохранением графа. Добавить проверки на наличие файла для считывания и проверки на корректный формат записи при считывании.