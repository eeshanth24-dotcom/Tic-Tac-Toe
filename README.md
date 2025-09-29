import java.util.Arrays;
import java.util.InputMismatchException;
import java.util.Scanner;

public class TicTacToe {
    
    private char[] board;
    // The current player, 'X' or 'O'.
    private char currentPlayer;
    // Scanner to get user input.
    private Scanner scanner;

    // Constructor to initialize the game.
    public TicTacToe() {
        // Initialize the board with empty spaces.
        board = new char[9];
        Arrays.fill(board, ' ');
        currentPlayer = 'X'; // Player X always starts.
        scanner = new Scanner(System.in);
    }

    // Main method to run the game.
    public static void main(String[] args) {
        // Create a new game instance.
        TicTacToe game = new TicTacToe();
        // Start the game loop.
        game.playGame();
    }

    // The main game loop.
    public void playGame() {
        boolean gameOn = true;
        System.out.println("Welcome to Tic-Tac-Toe!");
        System.out.println("Player X starts. Enter a number from 1-9 to place your move.");

        // Loop until the game is over.
        while (gameOn) {
            displayBoard();
            System.out.println("Player " + currentPlayer + ", it's your turn.");

            try {
                // Get the player's move.
                int move = getPlayerMove();
                // Place the move on the board.
                placeMove(move);

                // Check for a winner or a tie.
                if (checkWin()) {
                    displayBoard();
                    System.out.println("Player " + currentPlayer + " wins! Congratulations!");
                    gameOn = false;
                } else if (checkTie()) {
                    displayBoard();
                    System.out.println("The game is a tie! No one wins.");
                    gameOn = false;
                } else {
                    // Switch to the other player.
                    switchPlayer();
                }
            } catch (InputMismatchException e) {
                // Handle invalid input (e.g., non-numeric).
                System.out.println("Invalid input. Please enter a number.");
                // Clear the scanner buffer.
                scanner.next();
            }
        }
        // Close the scanner when the game is finished.
        scanner.close();
    }

    // Displays the current state of the board.
    public void displayBoard() {
        System.out.println("-------------");
        for (int i = 0; i < 9; i += 3) {
            System.out.println("| " + board[i] + " | " + board[i + 1] + " | " + board[i + 2] + " |");
            System.out.println("-------------");
        }
    }

    // Gets the player's move from the console.
    private int getPlayerMove() {
        while (true) {
            try {
                System.out.print("Enter your move (1-9): ");
                int move = scanner.nextInt();
                // Validate the move.
                if (isValidMove(move)) {
                    return move;
                } else {
                    System.out.println("This position is already taken or invalid. Please choose another.");
                }
            } catch (InputMismatchException e) {
                // Handle non-integer input.
                System.out.println("Invalid input. Please enter a number from 1 to 9.");
                // Clear the scanner buffer.
                scanner.next();
            }
        }
    }

    // Checks if a move is valid.
    private boolean isValidMove(int move) {
        // Check if the move is within the valid range (1-9) and the spot is empty.
        return move >= 1 && move <= 9 && board[move - 1] == ' ';
    }

    // Places the player's move on the board.
    private void placeMove(int move) {
        board[move - 1] = currentPlayer;
    }

    // Switches the current player.
    private void switchPlayer() {
        currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
    }

    // Checks if there is a winner.
    private boolean checkWin() {
        // Winning combinations (rows, columns, diagonals).
        int[][] winCombinations = {
            {0, 1, 2}, {3, 4, 5}, {6, 7, 8}, // Rows
            {0, 3, 6}, {1, 4, 7}, {2, 5, 8}, // Columns
            {0, 4, 8}, {2, 4, 6}             // Diagonals
        };

        // Loop through all winning combinations.
        for (int[] combo : winCombinations) {
            // Check if the board has the same character at all three positions of the combination.
            if (board[combo[0]] == currentPlayer &&
                board[combo[1]] == currentPlayer &&
                board[combo[2]] == currentPlayer) {
                return true;
            }
        }
        return false;
    }

    // Checks if the game is a tie.
    private boolean checkTie() {
        // The game is a tie if all spots on the board are filled.
        for (char spot : board) {
            if (spot == ' ') {
                return false; // Found an empty spot, so it's not a tie yet.
            }
        }
        return true; // All spots are filled.
    }
}
