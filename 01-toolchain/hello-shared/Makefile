
CROSS_COMPILE ?=
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra -fPIC
LDFLAGS = -L. -Wl,-rpath,'$$ORIGIN'

LIB = libmessage.so
TARGET = hello

all: $(TARGET)

$(LIB): message.o
	$(CC) -shared -o $@ $^

message.o: message.c message.h
	$(CC) $(CFLAGS) -c message.c -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o $@

$(TARGET): main.o $(LIB)
	$(CC) -o $@ main.o $(LDFLAGS) -lmessage

clean:
	rm -f *.o $(LIB) $(TARGET)

.PHONY: all clean
