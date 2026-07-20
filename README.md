📌 Problem Statement

Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

💡 Approach

We use a stack to store indices instead of characters.

Initialize the stack with -1 as a base index.
Traverse the string character by character.
If the current character is '(', push its index onto the stack.
If the current character is ')':
Pop the top element from the stack.
If the stack becomes empty, push the current index as the new base.

Otherwise, calculate the length of the current valid substring using:

  current_length = current_index - stack[-1]
  
Update the maximum length if the current valid substring is longer.

Using indices instead of characters allows us to calculate the length of valid substrings efficiently.

📝 Algorithm

Initialize:
stack = [-1]
max_len = 0
Traverse the string.
If '(', push its index.
Else (')'):
Pop from the stack.
If the stack is empty:
Push the current index.
Else:
Update max_len = max(max_len, current_index - stack[-1]).
Return max_len.

⏱️ Time Complexity
O(n)

Each index is pushed and popped at most once.

💾 Space Complexity
O(n)

In the worst case (all '('), the stack stores all indices.
