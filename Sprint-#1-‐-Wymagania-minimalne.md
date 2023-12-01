***

Cytat z naszego proposala:

"
A. Wymagania minimalne
Pracę nad projektem badawczym zaczniemy od przy-
gotowania danych treningowych i testowych. Zbiór te-
stowy będzie składał się z małej liczby przykładów,
wybranych ręcznie, które posłużą do oceny niepewności.
Kluczowym będzie stworzenie architektur sieci gęstych
i splotowych, na których przeprowadzane będą ekspe-
rymenty. Kolejnym etapem będzie zaimplementowanie
działania Standard Dropout, DropConnect [2], Spatial
Dropout [3] oraz Cutout Dropout [4]
"

***

1. Przygotowanie zbioru danych według wcześniejszej specyfikacji. Osobny folder do zdjęć - każdy ma mieć lokalnie, na gita nie wrzucamy - folder do gitignore. W kodzie zapisać "jeśli w folderze data/ nie ma fotek to pobierz. https://pytorch.org/vision/stable/generated/torchvision.datasets.CIFAR10.html
2. Implementacja pipeline'u uczenia. Przygotowanie danych -> uczenie (mlflow) -> zapisywanie (wizualizacja z pkt 4.)
3. Implementacja modeli i odpowiadających im Dropoutów - zacząć od dense, potem cnn; każdy model w osobnym pliku (TODO, możliwe że każdy dropout też w osobnym pliku)
 - Dense:
   - Standard Dropout - zaimplementowane w PyTorch
   - DropConnect - trzeba przejrzeć stacka, czy ktoś tego nie napisał (https://stackoverflow.com/questions/59970510/dropconnect-implementation-in-pytorch?fbclid=IwAR1Xutkx2j9PM4ciW6s84Upi1wq59mzRscj54VHukOu73cL1tw4-mzZ7wSY)
 - *CNN
   - Standard Dropout - chyba zaimplementowane w PyTorch - trzeba sprawdzić czy działa jak powinno, możliwe że jest taki parametr w konstruktorze
   - Spatial Dropout - jest zaimplementowany w PyTorch (na 99%, https://pytorch.org/docs/stable/generated/torch.nn.Dropout2d.html?fbclid=IwAR0QsFrqzsN1CVvP5An4GrJ6rq9YyGs-j7E73J9FgPaM1fwI98rENmVFPXE)
   - CutOut Dropout - trzeba napisać samemu

4. Implementacja funkcji wizualizującej niepewność względem wielkości modyfikacji 
5. *Implementacja funkcji morfującej (przechodzenie zdjęcia w zdjęcie)
6. *Poszukanie przykładów "prawdziwych" morfów z jednej klasy w drugą. Może są jakieś prace z takimi morfami, może są gdzieś gify, albo nawet