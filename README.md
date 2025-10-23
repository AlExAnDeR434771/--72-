# Пестерев Александр Владимирович
#ИИ-72
#Сложность сложная (C)

# №1
P_figure = int(input("Введите площадь треугольника(7): "))
while type(P_figure) != int:
    try:
        n = int(P_figure)
    except ValueError:
        P_figure = int(input("Введите площадь треугольника(7): "))

symbol_figure = input("выберите символ для фигуры:")


for i in range(3, P_figure):
    for j in range(0, P_figure):
        if (i == 0 or i == P_figure - 1 or j == i or j == P_figure - i - 1):
            print(symbol_figure, end="")
        else:
            print(" ", end="")
    print()

# №3

import random
def generate_matrix(rows, cols, low=0, high=9):
    return [[random.randint(low, high) for _ in range(cols)] for _ in range(rows)]
def shift_matrix_left(matrix):
    shifted = []
    for row in matrix:
        shifted.append(row[1:] + [row[0]])
    return shifted
rows = int(input("Введите число строк матрицы: "))
cols = int(input("Введите число столбцов матрицы: "))
matrix = generate_matrix(rows, cols)
print("Исходная матрица:")
for row in matrix:
    print(row)
shifted_matrix = shift_matrix_left(matrix)
print("\nМатрица после сдвига влево на 1 элемент:")
for row in shifted_matrix:
    print(row)
