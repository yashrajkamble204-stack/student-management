# game
X\O fun game
## rules
1  two-player game on a 3×3 grid 
2 a two-player game on a 3×3 grid where you take turns placing X and O marks to get three in a row horizontally, vertically, or diagonally
(image)https://thumb.wikimedia.org/wikipedia/commons/thumb/3/32/Tic_tac_toe.svg/1280px-Tic_tac_toe.svg.png?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=thumbnail
(game) code-def print_board(board):
    print("\n")
    print(f" {board[0]} | {board[1]} | {board[2]} ")
    print("---+---+---")
    print(f" {board[3]} | {board[4]} | {board[5]} ")
    print("---+---+---")
    print(f" {board[6]} | {board[7]} | {board[8]} ")
    print("\n")


def check_winner(board, player):
    win_conditions = [
        (0, 1, 2), (3, 4, 5), (6, 7, 8),  # Rows
        (0, 3, 6), (1, 4, 7), (2, 5, 8),  # Columns
        (0, 4, 8), (2, 4, 6)              # Diagonals
    ]
    return any(
        board[a] == board[b] == board[c] == player
        for a, b, c in win_conditions
    )


def play_game():
    board = ["1", "2", "3", "4", "5", "6", "7", "8", "9"]
    current_player = "X"
    moves = 0

    print("Welcome to XO! Pick a position from 1 to 9.")

    while moves < 9:
        print_board(board)
        choice = input(f"Player {current_player}, enter your move (1-9): ")

        if not choice.isdigit() or not (1 <= int(choice) <= 9):
            print("Invalid input. Please enter a number between 1 and 9.")
            continue

        pos = int(choice) - 1
        if board[pos] in ["X", "O"]:
            print("That spot is already taken. Try again.")
            continue

        board[pos] = current_player
        moves += 1

        if check_winner(board, current_player):
            print_board(board)
            print(f"Player {current_player} wins!")
            return

        current_player = "O" if current_player == "X" else "X"

    print_board(board)
    print("It's a draw!")


if __name__ == "__main__":
    play_game()

