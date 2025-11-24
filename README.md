# Student-Budget-planner
This projects contains the code for the student budget planner.

categories = ["Rent", "Food", "Transport", "Books", "Entertainment", "Misc"]
planned = [5000, 2000, 800, 500, 800, 400]
actual = [0,0,0,0,0,0]
notes = ["","","","","",""]

def show_plan():
    print("MONTHLY BUDGET")
    print("Logo:", LOGO)
    print("Category Planned Spent")
    for i in range(len(categories)):
        print(categories[i].ljust(13), str(planned[i]).rjust(8), str(actual[i]).rjust(8))

def add_expense():
    while True:
        print("type category name or 'done'")
        c = input().strip()
        if c.lower() == "done":
            break
        found = -1
        for i in range(len(categories)):
            if categories[i].lower() == c.lower():
                found = i
        if found == -1:
            print("unknown category, add new? y/n")
            r = input().strip()
            if r.lower() == 'y':
                categories.append(c)
                planned.append(0)
                actual.append(0)
                notes.append("")
                found = len(categories)-1
            else:
                print("skip")
                continue
        print("enter amount")
        try:
            amt = float(input().strip())
        except:
            print("bad number")
            continue
        actual[found] = actual[found] + amt
        print("add a note? or press enter")
        n = input()
        if n.strip() != "":
            notes[found] = notes[found] + "; " + n
        print("added")

def calc_summary():
    total_planned = 0
    total_spent = 0
    for i in range(len(planned)):
        total_planned = total_planned + planned[i]
    for i in range(len(actual)):
        total_spent = total_spent + actual[i]
    return total_planned, total_spent

def print_report():
    p, s = calc_summary()
    show_plan()
    print("-----------------------------")
    print("TOTAL Planned:", p)
    print("TOTAL Spent:", s)
    if s > p:
        print("You are over budget by", s - p)
    else:
        print("You are under budget by", p - s)
    for i in range(len(categories)):
        if planned[i] > 0:
            diff = planned[i] - actual[i]
            if diff < 0:
                print(categories[i], "over by", -diff)
            else:
                print(categories[i], "left", diff)

def simple_adjust():
    for i in range(len(categories)):
        if actual[i] > planned[i]:
            planned[i] = planned[i] + (actual[i] - planned[i])

def run():
    while True:
        print("commands: show, add, report, adjust, exit")
        cmd = input().strip()
        if cmd == 'show':
            show_plan()
        elif cmd == 'add':
            add_expense()
        elif cmd == 'report':
            print_report()
        elif cmd == 'adjust':
            simple_adjust()
            print("adjusted planned to match overspend")
        elif cmd == 'exit':
            break
        else:
            print("unknown")

if __name__ == '__main__':
    run()
