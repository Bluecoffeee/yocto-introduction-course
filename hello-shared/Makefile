CC		:= $(CROSS_COMPILE)gcc
CFLAGS	:= -Wall -Wextra -Werror
LDFLAGS	:= -shared

LIB		:= libmessage.so
TARGET	:= hello

.PHONY: all clean

all: $(TARGET)

$(TARGET): main.c message.h $(LIB)
	$(CC) -o $@ $< -L. -lmessage -Wl,-rpath,'$$ORIGIN'

$(LIB): message.o
	$(CC) $(CFLAGS) $(CPPFLAGS) $(LDFLAGS) -o $@ $^

message.o: message.c message.h
	$(CC) $(CFLAGS) $(CPPFLAGS) -fPIC -o $@ -c $<

clean:
	rm -f $(TARGET) $(LIB) *.o