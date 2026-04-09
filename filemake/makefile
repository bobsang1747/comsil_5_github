CC = gcc
target = animal_exe
objects = dog.o blackcow.o turtle.o main.o
$(target):$(objects)
	$(CC) -o $(target) $(objects)
dog.o : dog.c animal.h
	$(CC) -c -o dog.o  dog.c
blackcow.o : blackcow.c animal.h
	$(CC) -c blackcow.c 
turtle.o : turtle.c animal.h
	$(CC) -c turtle.c
main.o : main.c animal.h
	$(CC) -c main.c
.PHONY : clean
clean :
	rm $(target) $(objects)






