# Student-Budget-planner
This projects contains the code for the student budget planner.

Student Monthly Budget Planner (Python)
This is a super basic monthly budget tool for students who just need something quick to stop their
money from evaporating every week. It&#39;s not clean, it&#39;s not professional, it’s just a rough little
program that lets you write down what you planned to spend and what you actually blew through.
That’s it.
Problem Definition
Most students don’t keep track of anything. Money comes in, disappears, and then they act
surprised. This program is just a simple way to stop that from happening by giving you a place to
dump your expenses and see, clearly, where things went sideways.
Requirement Analysis
The tool should let the user:
 see a basic list of spending categories
 add spending to any of them
 make new categories when you realize you forgot something
 write small notes if you want to remember why you spent it
 check the planned money vs the actual money
 see which categories went overboard
 adjust the planned numbers if the whole thing turns into chaos
Top-Down Design / Modularization
Nothing fancy:
1. A few lists holding categories, planned values, actual spending, and notes
2. A function that prints the current budget table
3. A function that adds expenses into the right category
4. A function that totals everything and compares numbers
5. A function that prints a simple report
6. A tiny adjust function to fix planned amounts
7. One main loop that just keeps asking what you want to do
Algorithm Development (Short Explanation)
1. Start program
2. Show commands
3. Let user choose
4. Add stuff, fix stuff, or check stuff
5. Repeat until user finally types &quot;exit&quot;

Implementation
The tool uses:
 plain Python lists, nothing special
 simple loops and basic conditions
 direct text input
 no extra libraries
It works anywhere Python works.
Testing and Refinement
Tried out cases like:
 normal spending
 adding wrong input
 creating new categories on the fly
 overspending a category
 doing multiple rounds
Everything behaves as expected for a rough budget tool.
Expected Outcome
The program helps students:
 see what they planned vs what they actually spent
 avoid losing track of small expenses
 understand which category is draining their money
It’s rough, simple, and direct — exactly enough for someone who just wants a no-nonsense monthly
budget tracker without trying to
