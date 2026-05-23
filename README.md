Session 2.2 — Post-Class Assignments
Work through Set 1 + the mini-build. Set 2 is bonus — try it if you want extra practice. Tools: Google Colab. One new notebook called s2-2-homework.ipynb.

How to do these problems
Open Colab → New notebook → name it s2-2-homework.ipynb.
For each problem, create a new code cell.
Try without peeking at the solutions at the bottom. Sit with the problem before scrolling — confusion is the job.
If a problem feels impossible, write down what you tried and where you got stuck. Bring it to Session 3.1.
Save the notebook (auto-saves to your Google Drive).
Set 1 — Drill (10 problems)
1. Comparisons return Booleans
Without running, predict — then run — what each prints:

print(5 == 5)
print(5 != 5)
print(10 > 3)
print(10 <= 10)
print("apple" == "Apple")
Why does the last one print False?

2. The if skeleton
Create score = 85. Write an if statement that prints "You passed!" only if score is at least 50. Try with score = 30 to confirm it skips silently.

🔍 Visual cheat sheet — the if-elif-else flow (use this for Q3 + Q5)

💡 Python checks conditions top to bottom and stops at the first True. That's why order matters in elif chains.

3. The else fallback
Create password = "letmein". Write a script: if password == "secret123", print "Access Granted". Otherwise, print "Intruder Alert!". Try both passwords.

4. The = vs == trap
Predict (in a comment), then run:

age = 18
if age = 18:
    print("Just turned adult!")
What error do you get? Fix it so it correctly checks if age is 18.

5. Movie ticket pricing
Write a function-free script that prices a movie ticket based on age:

< 12 → "Child ticket: ₹150"
12–17 (inclusive) → "Teen ticket: ₹250"
18–59 → "Adult ticket: ₹350"
60+ → "Senior ticket: ₹200"
Test with age = 10, age = 16, age = 30, age = 70.

🎬 One-click visualizer: open this in Python Tutor — code is pre-loaded. Click Visualize Execution and step through to see which branch Python actually runs.

6. The and rule
You're approving loans. Create:

income = 60000
credit_score = 720
Write an if statement: only if both income >= 50000 and credit_score >= 700, print "Loan Approved!". Otherwise print "Loan Denied.".

7. The or rule
Create:

has_ticket = False
on_guest_list = True
Print "Welcome!" if either is True, otherwise print "Sorry, no entry.".

8. The not operator
Create is_weekend = True. Use not to print "Go to work." if it is not the weekend, and "Sleep in." if it is.

9. Membership decision
Given:

allowed_users = {"admin", "alice", "bob"}
current_user = "charlie"
Write an if/else that prints "Access granted" if current_user is in allowed_users, else "Access denied".

10. Empty cart check
Given cart = []:

If cart is empty (length 0), print "Cart is empty.".
Else if it has fewer than 5 items, print "Small order.".
Otherwise, print "Big order — free delivery!".
Test with cart = [], cart = ["milk"], and cart = ["milk", "bread", "eggs", "butter", "sugar", "salt"].

Set 2 — Bonus (5 problems)
11. Nested decisions
Build the entry logic for a concert.

Outer check: do they have a ticket?
If yes, inner check: are they VIP?
If yes: print "Welcome! Backstage pass attached.".
If no: print "Welcome! Please head to general seating.".
If they don't have a ticket: print "Cannot enter without a ticket.".
Test all three combinations (ticket+VIP, ticket-only, no ticket).

12. The or shortcut
Predict (in a comment), then run:

x = 0
if x:
    print("Truthy")
else:
    print("Falsy")
Then try the same with x = 1, x = "", x = "hello", x = [], x = [0].

What does Python consider "falsy" by default? (Hint: empty containers, zero, and None are all falsy.)

13. Grade letter
Write a script that converts a numeric score to a letter grade:

90 ≤ score ≤ 100 → "A"
80 ≤ score < 90 → "B"
70 ≤ score < 80 → "C"
60 ≤ score < 70 → "D"
score < 60 → "F"
score < 0 or score > 100 → "Invalid score"
Use and to combine the upper/lower bounds in the first check (score >= 0 and score <= 100).

14. Dictionary-driven decisions
Given:

weather = {"city": "Delhi", "temp_c": 38, "raining": False}
Print:

"Stay hydrated" if temp_c >= 35.
"Take an umbrella" if it's raining.
"Perfect weather" if it's not raining and temperature is between 18 and 28 (inclusive).
Use .get() for safe access. (Try also setting weather["temp_c"] = 25 and weather["raining"] = False to test.)

15. Spot the bugs
This code has at least four bugs. Find and fix them all:

score = 85

if score = 100
    print("Perfect!")
elif score >= 50:
print("You passed.")
else score < 50:
    print("You failed.")
💡 Stuck on Q15? Click for a hint about what to look for
Mini-Build — "Automated Loan Officer"
Build a small program that decides loan eligibility — the kind of logic real banks run.

Spec
Take three input variables (set them at the top of the cell):
age = 28
salary = 75000
has_existing_debt = False
The decision logic, in order:
If age < 21: print "Rejected: Applicant is too young." and stop.
Else if salary < 40000: print "Rejected: Salary requirement not met." and stop.
Else (age and salary OK):
If has_existing_debt is True: print "Approved for Standard Card (due to existing debt).".
Else: print "Approved for Premium Rewards Card!".
Test with all four combinations:
age=19, salary=80000, has_existing_debt=False → too young
age=25, salary=30000, has_existing_debt=False → salary too low
age=30, salary=80000, has_existing_debt=True → standard
age=28, salary=95000, has_existing_debt=False → premium
Constraints
Use if, elif, and else at least once each.
Use at least one nested if.
Use f-strings in your output to include the applicant's age and salary in each message.
Keep it under 20 lines of code.
Bonus Mini-Build — "Smart Thermostat" (optional)
🟡 Optional. A taste of how dicts + if/elif drive real device logic.

The problem
You're building the brain of a smart thermostat. Given a sensor reading dictionary, decide what action to take.

Spec
Create:
sensor = {"temp_c": 28, "humidity": 70, "occupied": True}
Decision logic:
If the room is not occupied (occupied is False), print "Idle — no one home." and stop.
Else (someone is home):
If temp_c >= 30: print "AC ON — cooling.".
Elif temp_c <= 18: print "Heater ON — warming.".
Elif humidity >= 80: print "Dehumidifier ON.".
Else: print "Comfort range — standing by.".
Test with at least four scenarios:
Empty room → idle
Hot day, occupied → AC on
Cold morning, occupied → heater on
Humid + comfortable temperature, occupied → dehumidifier
Pleasant + occupied → standing by
Constraints
Use .get() for every dictionary access (with sensible defaults).
Use not to check occupied is False.
Use nesting — the temperature checks only matter once we know the room is occupied.
💡 Stuck on a step? Click for graduated hints
🛠️ Stuck? Visualise it
if/elif/else flow can be hard to see if you're just reading code. Use these.

Tool	What it's for
🔍 Python Tutor	Paste your if-chain, hit "Visualize Execution", step through. You'll see Python skip past the false branches and run only the matching one — the magic of branching becomes obvious.
📖 Python docs — if statements	Official reference for if/elif/else.
📋 Python docs — Boolean operations	Detailed rules for and, or, not.
📚 W3Schools — Python conditions	Beginner cheatsheet — fast lookup with examples.
Try this in Python Tutor: paste any of the homework problems into pythontutor.com/visualize.html, step through, and watch which branch Python actually enters. The "did it really skip the others?" feeling vanishes.

Reflection — write in a markdown cell
What clicked today? One thing that made sense quickly.
What's still fuzzy? One thing you'd want me to re-explain in 3.1. Be specific.
if vs. elif vs. else — in your own words: when do you reach for each? Try one sentence per keyword.
Preview — Session 3.1
Title: Iteration and Loop Mastery

So far we've made decisions on one value at a time. But what if you have a list of 1,000 students and want to grade each one? Or a dictionary of 50,000 product prices and want to apply a 10% discount across the board? You don't write 1,000 if statements — you write a loop. Next class we learn for and while — the way Python automates repetition. Combined with the if/else you just learned, this is where your scripts start feeling like real software.

Solutions — try first, then peek
