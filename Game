board = []
top = []
board_row = 5
board_column = 5
player = False
p1_color = "🔵"
p2_color = "🟢"
colors = ["🟢","🔴","🟠","🟡","🔵","🟣","🟤","⚫"]

def create():
    global board
    global top
    board = [["⚪" for i in range(board_column)] for j in range(board_row)]
    top = [0 for i in range(board_column)]

def refresh():
    print("\n+" + "-" * board_column*3 + "-+", sep = "")
    for i in board:
        print("| ", end = "")
        for j in i:
            print(j, end = " ")
        print("|")
    print("+" + "-" * board_column*3 + "-+", sep = "")
    print("   ", end = "")
    for i in range(1, board_column+1):
        print(str(i) + "  ", sep = "", end = "")
    print()

def add(row):
    global player
    if top[row] == board_row:
        print("Row filled")
    else:
        if player:
            board[(-1*top[row])-1][row] = p2_color
        else:
            board[(-1*top[row])-1][row] = p1_color
        top[row] += 1
        player = not(player)

def check():
    in_set = []
    
    for i in range(board_row):
        for j in range(board_column - 3):
            in_set = []
            for k in range(4):
                in_set.append(board[i][k+j])
            if four_check(in_set):
                return True

    for i in range(board_column):
        for j in range(board_row - 3):
            in_set = []
            for k in range(4):
                in_set.append(board[j+k][i])
            if four_check(in_set):
                return True

    for i in range(board_column - 3):
        for j in range(board_row - 3):
            in_set = []
            for k in range(4):
                in_set.append(board[j+k][i+k])
            if four_check(in_set):
                return True

    for i in range(board_column - 3):
        for j in range(board_column, board_row - 3, -1):
            in_set = []
            for k in range(4):
                in_set.append(board[j-1-k][i+k])
            if four_check(in_set):
                return True


    return False

def four_check(four):
    if len(set(four)) == 1 and list(set(four))[0] != "⚪":
        refresh()
        if list(set(four))[0] == p1_color:
            print("\n--- Player 1 has won! ---")
        if list(set(four))[0] == p2_color:
            print("\n --- Player 2 has won! ---")
        return True
    else:
        return False

print("\n~~~~~~ CONNECT FOUR ~~~~~~")

while True:
    print("\n------------------------------------")
    choice = int(input("1. Play\n2. Instructions\n3. Developers\n4. Settings\n5. Exit\n\nChoice: "))
    print()
    if choice == 1:
        create()
        refresh()
        while True:
            move = input(f"\nPlayer {int(player) + 1} move: ")
            if not(move.isnumeric() or move == "b"):
                print("Error in input")
                continue
            if move == "b":
                break
            if int(move) > board_column:
                print("Input too big")
                continue
            add(int(move)-1)
            if check():
                break
            refresh()
    elif choice == 2:
        print("It is a simple game of plot four.\nTry to make four in a row.\nTo return back, type \"b\".\nGame still work in progress.")
    elif choice == 3:
        print("Made by Tushar of 12A.")
    elif choice == 4:
        while True:
            ch = input("1. Adjust board size\n2. Change color of players\nChoice: ")
            if ch == "1":
                while True:
                    temp = input("Enter number of rows: ")
                    if temp == "b":
                        break
                    temp = int(temp)
                    if temp >= 4:
                        board_row = temp
                        create()
                    else:
                        print("Board size too small")
                        continue
                    temp = input("Enter number of columns: ")
                    if temp == "b":
                        break
                    temp = int(temp)
                    if temp >= 4:
                        board_column = temp
                        create()
                    else:
                        print("Board size too small")
                        continue
                    break
            elif ch == "2":
                while True:
                    c = input('Enter player 1 and player 2 color (eg: 1,2):\n🟢🔴🟠🟡🔵🟣🟤⚫\nChoice: ')
                    if c == "b":
                        break
                    p1_color = colors[int(c[0]) - 1]
                    p2_color = colors[int(c[2]) - 1]
                    break
            elif ch == "b":
                break
            else:
                print("Error in input. Try again")
    elif choice == 5:
        break
    else:
        print("Error in input.")
