**1. Dane treningowe**

CIFAR10 - 6 000 per klasa

Zbiór testowy:
 - 2 ręcznie wybrane przykłady, trudne do zgadnięcia
 - 2 losowo wybrane przykłady, spodziewamy się dobrych predykcji
 - Jeśli starczy czasu, możemy użyć GANa na cifarze, (kod https://machinelearningmastery.com/how-to-develop-a-generative-adversarial-network-for-a-cifar-10-small-object-photographs-from-scratch/) ale trzeba go wytrenować (podobno 100/200 epoch więc chyba git).

Zbiór treningowy 
 - 5 996 * 10 = 59 960 przykładów.

Augmentacja - robimy jeśli starczy czasu, spodziewamy się stabilniejszych predykcji podczas testowania z morfizmem i przechodzeniem zdjęcia w zdjęcie, fajnie by było wsm mieć, całkiem mały nakład pracy.


**2. Modele**
(Nie) używamy dropoutu podczas uczenia - chyba w dokumencie trenowali z prob=50%. Piszemy 5 plików z modelami - każde ze swoim dropoutem.

Dense:
 - Propozycja I:
   - 32x32x3 -> 1000
   - 1000    -> 100
   - 100     -> 10
CNN:
 - Propozycja I
   - 32 filtry
   - Dropout
   - maxPool
   - 64 filtry
   - Dropout
   - maxPool
   - Flatten
   - Dense na 10

**3. Dropouty**
 - Dense:
   - Standard Dropout - zaimplementowane w PyTorch
   - DropConnect - trzeba przejrzeć stacka, czy ktoś tego nie napisał (https://stackoverflow.com/questions/59970510/dropconnect-implementation-in-pytorch?fbclid=IwAR1Xutkx2j9PM4ciW6s84Upi1wq59mzRscj54VHukOu73cL1tw4-mzZ7wSY)

 - CNN:
   - Standard Dropout - chyba zaimplementowane w PyTorch - trzeba sprawdzić czy działa jak powinno, możliwe żę jest taki parametr w konstruktorze
   - Spatial Dropout - jest zaimplementowany w PyTorch (na 99%, https://pytorch.org/docs/stable/generated/torch.nn.Dropout2d.html?fbclid=IwAR0QsFrqzsN1CVvP5An4GrJ6rq9YyGs-j7E73J9FgPaM1fwI98rENmVFPXE)
   - CutOut Dropout - trzeba napisać samemu

**4. Inne**
 - Implementacja funkcji morfującej (przechodzenie zdjęcia w zdjęcie)
 - Poszukanie przykładów "prawdziwych" morfów z jednej klasy w drugą. Może są jakieś prace z takimi morfami, może są gdzieś gify, albo nawet 