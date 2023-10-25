# This project solves the problem of eight queens.

The eight Queens problem is a well—known combinatorial problem of placing pieces on a chessboard. The original formulation: "Arrange 8 queens on a standard 64-cell chessboard so that none of them is under the other's fight." It is assumed that the queen beats all the cells located vertically, horizontally and both diagonals.

Generalization of the problem is to arrange queens in the same way on an arbitrary rectangular field, in particular, a square one with side $n$.

# Formulation

Strictly mathematically, the problem can be formulated in several ways, for example, as follows: "Fill a matrix of size $8 × 8$
with zeros and ones so that the sum of all elements of the matrix is equal to 8, while the sum of elements in any column, row or diagonal row of the matrix does not exceed one".

The final goal set for the problem solver can be formulated in several ways:
* To build any one solution to the problem.
* Analytically prove that the solution exists.
* Determine the number of solutions.
* Build all possible solutions.
* Create a computer program that finds all possible solutions to the problem. One of the typical tasks for programming search algorithms.
Sometimes the formulation of the problem requires finding ways to arrange $N$ queens on the board $N × N$ cells (note that for $1 < N < 4$ the problem has no solution).

# Features of the solution

The total number of possible arrangements of 8 queens on a 64-cell board is $4 426 165 368 = \Large\frac{64!}{8!(64 − 8)!}$ (formula of combinations). The total number of possible locations satisfying the problem condition is 92. The set of these 92 arrangements is divided into 12 subsets (11 subsets of 8 arrangements and one of the four remaining ones), in each of which all the arrangements are obtained from each other by symmetry transformations: reflections from the vertical and horizontal axes, reflections from the diagonals of the board and rotations of 90, 180 and 270 degrees.
Modern computers already allow solving the problem (finding any or all solutions) by completely sorting through all possible placement options, but usually such a solution is considered incorrect: the problem solver is required to find an algorithm that would significantly reduce the amount of sorting. For example, it is obvious that there cannot be more than one queen on the same horizontal or vertical of the board, so the solution algorithm should not initially include in the search positions where two queens are on the same horizontal or vertical. Even such a simple rule can significantly reduce the number of possible locations: 
$16 777 216 = 8^8$ instead of 4 426 165 368. By generating permutations that are solutions to the problem of eight rooks, and then checking attacks on diagonals, you can reduce the number of possible locations to just $40 320 = 8!$. If, when generating positions, the diagonal attack condition is also taken into account, then the counting speed increases by an order of magnitude and the number of cycles for solving the problem will be 4022.

One of the typical algorithms for solving the problem is the use of a search with a return: the first queen is placed on the first horizontal, then each next one is placed on the next so that it is not beaten by previously installed queens. If there are no free fields at the next stage of setting, a step back occurs — the previously installed queen is rearranged.

# Realization
## main.py
``` python
    import time
    import cv2
    from board import Board


    class QueenPlaces:
        def __init__(self, size):   # присваивает значение размера мест для ферзя
            self.size = size

            self.solutions = []

        def solve(self):   # решает задачу о 8 ферзях
            rows = [""] * self.size
            self.find_queens(rows, 0)

        def find_queens(self, rows, column_index):   # ищет все возможные места размещения ферзя и проверяем их
            if column_index == self.size:
                self.solutions.append(rows.copy())
                self.show(rows)
                return True

            for column in range(self.size):
                if self.check_position(rows, column_index, column):
                    rows[column_index] = column
                    self.find_queens(rows, column_index + 1)

        def check_position(self, rows, column_index, column) -> bool:   # проверяет наличие пересечений ферзей по вертикали, горизонтали и диагонали; bool - Верно, нет пересечения/Ложь, есть пересечение
            for i in range(column_index):
                if rows[i] == column or rows[i] - i == column - column_index or rows[i] + i == column + column_index:
                    return False
            return True

        def show(self, rows: list):   # показывает найденные результаты(список столбцов с правильно найденными позициями)
            rows2d = [["Ф" if column == rows[row] else "-" for column in range(self.size)] for row in range(self.size)] # обозначает в списке буквой 'Ф' места, где стоит ферзь, '' места, где его нет
            print(f"Решение {len(self.solutions)}:")   # печатает номер решения перед списком
            for row in rows2d:
                print(row)
            print("\n", "-" * 50, "\n")   # печатает разделение между списками/решениями

    if __name__ == '__main__':
        size = 8 

        qp = QueenPlaces(size)

        start_time = time.time()

        qp.solve()

        end_time = time.time()

        print(f"Найдено {len(qp.solutions)} решения за {str(end_time - start_time)[:7]} секунды.")   # печатает время, за которое были найдены все возможные решения

        for solution_index, rows in enumerate(qp.solutions):   
            board = Board(size=size)   # задаёт размер визуализируемой доски
            
            for row_index, column_index in enumerate(rows):   # расставляет ферзей на шахматной доске
                board.put('queen', (row_index, column_index))

            board.draw()   # визуализирует ферзей с помощью OpenCV                                                                    

            board.panel = cv2.putText(board.panel, f'Solution {solution_index}', (10, 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 255), 2, cv2.LINE_AA)   # показывает номер решения в левом углу изображения

            board.show()   # визуализирует шахматную доску с помощью OpenCV
```

## utils.py
``` python
    import os

    DATA_DIR = 'data'
    RESULTS_DIR = 'results'
    IMG_DIR = os.path.join(DATA_DIR, 'img')
    PIECES_DIR = os.path.join(IMG_DIR, 'pieces')

    COLOR_SCHEME = {
        0: {
            1: (0, 0, 0),
            0: (255, 255, 255),
        },
        1: {
            0: (181, 217, 240),
            1: (99, 136, 181)

        }
    }

    PIECES = {
        "queen": {"path": os.path.join(PIECES_DIR, 'queen.png')}
    }


    def make_dirs(path):
        os.makedirs(path, exist_ok=True)
        return path
```

## board.py
``` python
    import cv2
    import numpy as np
    from utils import PIECES, COLOR_SCHEME

    class Board():
        def __init__(self, size, mode=1, cell_length=100):   # задаёт значения резмера шахматной доски
            self.size = size
            self.cell_length = cell_length
            self.mode = mode
            self.create()

        def create(self):   # создаёт n x n шахматную доску на основе значений её размера
            get_row = lambda size, shift: [{"type": (cell_index + shift) % 2, "piece": None} for cell_index in range(size)]
            self.board = [get_row(self.size, _ % 2) for _ in range(self.size)]

            self.panel_length = self.cell_length * self.size
            self.panel = np.zeros([self.panel_length, self.panel_length, 3], dtype=np.uint8)
            self.panel.fill(255)
            for row_index, row in enumerate(self.board):
                for column_index, column in enumerate(row):
                    cell_start = (row_index * self.cell_length, column_index * self.cell_length)
                    cell_end = ((row_index + 1) * self.cell_length, (column_index + 1) * self.cell_length)

                    self.panel = cv2.rectangle(self.panel, cell_start, cell_end, COLOR_SCHEME[self.mode][column['type']], -1)

            self.panel = cv2.cvtColor(self.panel, cv2.COLOR_BGR2BGRA)

        def put(self, piece: str, cell: tuple) -> bool:   # ставит фигуру в нужную ячейку на шахматной доске; tuple это Координаты области на двухмерной шахматной доске, где нужно разместить фигуру; bool - задаём статус операции put как логический
            row, column = cell
            self.board[row][column]['piece'] = piece
            return True

        def draw(self):    # рисует и показываем доску на изображении
            for row_index, row in enumerate(self.board):
                for column_index, column in enumerate(row):
                    if not column['piece']:
                        continue

                    xmin = row_index * self.cell_length
                    ymin = column_index * self.cell_length
                    xmax = (row_index + 1) * self.cell_length
                    ymax = (column_index + 1) * self.cell_length

                    piece_img = self._get_piece(column['piece'])
                    mask = piece_img[..., 3:] / 255.0
                    self.panel[ymin:ymax, xmin:xmax] = (1.0 - mask) * self.panel[ymin:ymax, xmin:xmax] + mask * piece_img

        def show(self):
            cv2.imshow("Solution", self.panel)
            cv2.waitKey()

        def write(self, path):
            cv2.imwrite(path, self.panel)

        def _get_piece(self, piece_name):
            piece = PIECES.get(piece_name, None)
            if not piece:
                raise KeyError(f"Неверное значение фигур. Используйте: {PIECES.keys()}")

            piece_img = piece.get('img', None)

            if piece_img is None:
                piece_path = piece['path']

                piece_img = cv2.imread(piece_path, cv2.IMREAD_UNCHANGED)
                piece_img = cv2.resize(piece_img, (self.cell_length, self.cell_length))

                PIECES[piece_name]['img'] = piece_img

            return piece_img


    if __name__ == '__main__':
        board = Board(size=8)
        board.draw()
```
