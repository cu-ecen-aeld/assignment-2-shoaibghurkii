# Compiler
CC := $(CROSS_COMPILE)gcc

# Compiler flags
CFLAGS := -Wall -Werror

# Default target
all: writer

# Compile source file into object file
writer.o: writer.c
	$(CC) $(CFLAGS) -c writer.c -o writer.o

# Link object file to create executable
writer: writer.o
	$(CC) writer.o -o writer

# Clean previous build artifacts
clean:
	rm -f writer.o

.PHONY: all clean
