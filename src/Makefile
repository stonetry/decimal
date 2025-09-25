CC = gcc
CFLAGS = -Wall -Werror -Wextra -std=c11
LDFLAGS = -lcheck
SOURCES = arithmetic.c comparison.c convert_and_pars.c other.c service_fun.c sup_arithmetic.c sup_convert.c big_sup.c 
LIBS = $(shell pkg-config --libs check)
GCOVFLAGS = -fprofile-arcs -ftest-coverage
SRC = my_test_dir/add_sub_test.c my_test_dir/comparison_test.c my_test_dir/mul_test.c my_test_dir/test.c my_test_dir/div_test.c my_test_dir/other_fun_test.c my_test_dir/from_dec_to_float.c my_test_dir/from_decimal_to_int_test.c my_test_dir/from_float_to_decimal_test.c my_test_dir/from_int_to_decimal_test.c
OBJECTS = $(SOURCES:.c.h = .o)
EXECUTABLE = s21_decimal

# all: $(EXECUTABLE)

# $(EXECUTABLE):
# 	$(CC) $(OBJECTS) $(SRC) $(CFLAGS) $(LDFLAGS) -o $@

# clang:
# 	clang-format -i $(SOURCES) $(SRC)

# rebuild: clean $(EXECUTABLE)

# clean:
# 	rm -f $(EXECUTABLE)


all: s21_decimal.a

clang:
	clang-format -i $(SRC)

test: s21_decimal.a
	$(CC) $(CFLAGS) $(SRC) s21_decimal.a -o test $(LIBS)
	./test

gcov_report: 
	$(CC) $(CFLAGS) $(GCOVFLAGS) $(SRC) $(SOURCES) -o gcov.out $(LIBS) 
	./gcov.out 
	lcov -t "s21_decimal" -o s21_decimal.info -c -d . -q --rc branch_coverage=1
	lcov -r s21_decimal.info -o s21_decimal.info --rc branch_coverage=1
	genhtml -o coverage_report s21_decimal.info -q --rc branch_coverage=1

s21_decimal.a:
	gcc $(FLAGS) -c $(SOURCES)
	ar rcs s21_decimal.a *.o
	@rm *.o

clean:
	rm -rf *.o *.a test *.gcda *.gcno coverage.info coverage_report s21_decimal.info gcov.out report

v: test
	valgrind --tool=memcheck --leak-check=yes --log-file="temp" ./test
