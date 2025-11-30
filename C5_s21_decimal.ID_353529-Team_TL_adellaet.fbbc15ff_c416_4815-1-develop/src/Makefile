CC=gcc
CFLAGS=-Wall -Wextra -Werror -std=c11
LIBFLAGS=-lm -lpthread

ifeq ($(shell uname), Darwin)
    CFLAGS += -I/opt/homebrew/Cellar/check/0.15.2/include
    LIBFLAGS += -L/opt/homebrew/Cellar/check/0.15.2/lib -lcheck
endif

ifeq ($(shell uname), Linux)
    CFLAGS += -I/usr/include/check
    LIBFLAGS += -L/usr/lib -lcheck -lsubunit -lm
endif

CFILES=$(wildcard *.c)
OFILES=$(patsubst %.c, %.o, $(CFILES))

TEST_DIR=tests
TEST_CFILES=$(wildcard $(TEST_DIR)/test.c)
TEST_OFILES=$(patsubst %.c, %.o, $(TEST_CFILES))

all: s21_decimal.a

s21_decimal.a: $(CFILES)
	$(CC) -c $(CFLAGS) $(CFILES)
	ar rcs $@ $(OFILES)
	ranlib $@

test: clean $(TEST_CFILES) s21_decimal.a
	$(CC) $(CFLAGS) $(TEST_CFILES) s21_decimal.a -o test.out $(LIBFLAGS)
	./test.out

gcov_report: CFLAGS += -coverage
gcov_report: clean test
	gcov -f $(CFILES)
	mkdir report
	./test.out
	lcov --directory . --capture --output-file coverage.info
	genhtml coverage.info --output-directory ./report
	open report/index.html

check:
	clang-format -style='{BasedOnStyle: Google}' -n *.c */*.c
	clang-format -style='{BasedOnStyle: Google}' -n *.h */*.h
	cppcheck --enable=all --suppress=missingIncludeSystem *.c *.h	

clang:
	clang-format -style='{BasedOnStyle: Google}' -i *.c */*.c
	clang-format -style='{BasedOnStyle: Google}' -i *.h */*.h

clean:
	rm -f *.o *.a
	rm -f ./test.out
	rm -f *.gcno *.gcov *.gcda *.gch *.out
	rm -f *.info
	rm -fr ./report

.PHONY: all clean test s21_decimal.a  gcov_report check 