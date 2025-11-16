
# Tic-Tac-Toe Game

# Function to print the board
def print_board(board):
    for i in range(3):
        print(f" {board[i][0]} | {board[i][1]} | {board[i][2]} ")
        if i < 2:
            print("---|---|---")
        
# Function to check for a win
def check_win(board, player):
    # Check rows, columns and diagonals
    for i in range(3):
        if board[i][0] == board[i][1] == board[i][2] == player:  # Check rows
            return True
        if board[0][i] == board[1][i] == board[2][i] == player:  # Check columns
            return True
    if board[0][0] == board[1][1] == board[2][2] == player:  # Check diagonal
        return True
    if board[0][2] == board[1][1] == board[2][0] == player:  # Check reverse diagonal
        return True
    return False

# Function to check for a draw
def check_draw(board):
    for row in board:
        if " " in row:
            return False  # If there's any empty space, it's not a draw
    return True

# Function to handle the player turn
def player_turn(board, player):
    while True:
        try:
            move = int(input(f"Player {player}'s turn. Choose a position (1-9): "))
            if move < 1 or move > 9:
                print("Invalid input. Please choose a number between 1 and 9.")
                continue

            row = (move - 1) // 3
            col = (move - 1) % 3

            if board[row][col] == " ":
                board[row][col] = player
                break
            else:
                print("That position is already taken. Try again.")
        except ValueError:
            print("Invalid input. Please enter a number between 1 and 9.")

# Main function to play the game
def play_game():
    board = [[" " for _ in range(3)] for _ in range(3)]
    current_player = "X"  # X starts first

    while True:
        print_board(board)

        player_turn(board, current_player)

        if check_win(board, current_player):
            print_board(board)
            print(f"Player {current_player} wins!")
            break

        if check_draw(board):
            print_board(board)
            print("It's a draw!")
            break

        # Switch player
        current_player = "O" if current_player == "X" else "X"

# Run the game
if __name__ == "__main__":
    play_game()
