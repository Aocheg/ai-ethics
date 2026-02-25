# Part A: The Critical Distinction
## How have you used AI for coding so far?
From the very first time, I have used AI as an answer generator, Once a question or a problem is given to be solved, the next thing on my mind is how Ai will give me the answer. 
However as time goes by I started studying more of the problem of the problem with another mindset and i discovered that I begin to understand the questions when i give it time trying to break it down to the simplest way possible. From that point point my perception of AI usage change from answer generator to deeper understanding of the problems in order to solve the problems myself. 
  
## Do you ask AI for solution before trying yourself?
At the initial process, due to lack of understanding of what i am suppose to do, I consult AI before trying to solve the problem myself. However as times goes on that i begin to learn how to split problems into the simplest form for proper interpretations and also started understanding algorithm and how to assign them properly, I stopped asking AI for solution, rather i try to solve the problem to the best of my knowledge before asking AI for deeper understand and better ways to approach the problems.

## Can you explain code you've submitted without AI's help?
Yes, I can explain a code I have submitted without AI's help.

## What would have happen if AI was suddenly unavailable during an exam or interview?.
If I have always using AI as an answer generator, I will freeze because I will not be able to answer or defend any problems. However if I have always use AI as an amplifier for study, I will be able to attempt the problem or interview to the best of my knowledge because I use AI to further deepen my understanding thereby gaining more knowledge and not to cloud my sense of reasoning and understanding. Hence i will be able to attempt any problem presented before me.

## 2 identify your current pattern: Which learner are you?
My Current patterns is Learner B: AI is my learning amplifier.
I use AI to further broaden my knowledge about tasks or problem  after attempting it first to give me more insights on how to solve it. I use the following techniques: Why does this approach work?, What are the trade-offs?, I test my understanding by explaining the concepts, I then use AI to explore deeper option, not to avoid thinking.

## 3 Write a brief Paragraph: Where are you now, and where do you want to be?
Currently I am at the stage where I am adding more knowledge on foundational understanding of coding and problem-solving skills. I am moving from using using AI to get answers to using it as a tools that amplifier my knowledge. I am building my problem-solving skills and confidence in my ability to solve problem independently. I aspire to become independent and self-directed coder, able to solve complex challenges easily and also continue to broaden my knowledge and skills. I want to grow to become a proficient and innovative developer, capable of leveraging AI and other resourceful materials to drive my growth and learning. 

# Part B: The Wrong Way vs. The Right Way
## Track B: Write pseudocode for a palindrome check

```python
CREATE a function called is_palindrome tha receives strings(str) 
    
    SET left to 0

    SET right to LENGTH of str MINUS 1

    While left is LESS than right 

        CHECK through if strings at the left is alphanumeric while moving towards the centre.
    
        CHECK through if strings at the right is alphanumeric while moving towards the centre.
    
        ELSE IF  left string is not equal to right strings after converted to lower case
        
            return is not a palindrome
        ELSE
            Increment left
            Decrement right

    Retun True

END FUNCTION
```

## Implement your solution in Python
```python

def palindrome_check(s):
     
    left, right = 0, len(s) - 1
        
    while left < right:
        
        if not s[left].isalnum():
            left += 1 
            
        elif not s[right].isalnum():
            right -= 1
                   
        elif s[left].casefold() != s[right].casefold():
            return "is not a palindrome"
            #check through if left is not equal to right after converting all cases to lower, then return "is not a palindrome"
        
        else:
            left += 1 
            right -= 1
    
    return "is a palindrome"
    # Else return a Palindrome

# Test with examples: 
print(palindrome_check("racecar"))
print(palindrome_check("hello"))
print(palindrome_check("A man a plan a canal Panama"))

```
## Add a comments explaining your logic 
This program uses a two-pointer technique to check if a string is a palindrome. It starts with one pointer at the beginning and one at the end of the string, moving them toward the center. Non-alphanumeric characters are ignored using isalnum(), and characters are compared in a case-insensitive way using casefold(). If any pair of characters does not match, the function returns "is not a palindrome". If all characters match, it returns "is a palindrome"

## Step 2: Strategic AI use After you have a working solution, ask AI:

**_Time conmplexity_**: 
    Times Complexity is 0(n)
    Space complexity is 0(1) because i used only two integers (left, right) so it is very efficient 

**_Edge Cases_**:
    I used Palindrom("") which is correct but for stronger way i need to specify what strings dis returning to avoid crash of the code.

**_Alternative and trade-offs_**:
    I can also use [cleaned = ''.join(c.casefold() for c in s if c.isalnum())
    return cleaned == cleaned[::-1]], Which indicates that i can clean then reverse and will still get same result. 

**_How it performs on a very long strings_**:
    My code perform on a long stings by scanning the strings once which does not create extra memory, no copying and makes it very efficient. 


# Step 3: Reflection
## What did you learn by struggling first?
    The first thing I learn by struggling was using another method or another approach in writing my code. e.g replacing the function of .lower() with casefold which perform a better function compare to the .lower(). Also handling my memory complexity which requires a better function that the first one I used in my first project. That is replacing this function (s = s.replace (“  ”, “”)) which created more memory space because I was storing strings inside another strings. This made me learnt a new ways of writing that line to (if not s[left].isalnum(): left += 1) which shows each characters processed only once (I.e Linear Time), Uses two variables (left, right) and do not create a new string, so the memory is constant. 

## How is your understanding different than if you'd just asked for the solution?
    My understanding differs greatly than if I had just asked for solution because solving the problem myself gave me more insights to what I am dealing with, I also got to understand many other functions at the process of solving the problem and used them, thereby making my work more human based. 
    I had just ask so solution, I wouldn't have gain the knowledge of solving the problem myself, I wouldn't have gotten the in depth understanding of the problem. Hence the problem will keep looking strange each time I encounter such or similar problem.  

## Can you now implement similar functions (reverse a string, find duplicates) without AI?
    Yes, I can implement similar functions (reverse string) without AI’s help due to the knowledge I have acquired at the course of undertaking this project work.

## What mental model did you build?
    I built an Inversion Mental Model: This helps me focus on how to solve a problem by focusing on avoiding failure rather than just seeking success. 

# Part D: The Fairness Contract
## I will use AI when:
    • After I've attempted  to solve a problem for at least 20 minutes 
    • To understand why my solution works/doesn't and not to get an answers
    • To explore alternatives after I have gotten a working solution
    • I have consider possible edge cases and complexity of my work. 
## I will NOT use AI when:
    • I haven't tried the problem myself
    • I’m taking an assessment or test
    • I need to build fundamentals
    • Trying to understand the problem/Task 
## I know I'm using AI fairly when:
    • I can explain my code without looking at AI's response
    • I could solve similar problems without AI
    • I feel more confident in my abilities
    • 
## Sign and date this contract.
*Adanu Oche Gabriel*
*17/02/2026*

# Part E: Real-World Scenario Analysis
## #Interview
If you have always relied on AI, Implementation of catching system might be difficult or almost impossible to implement because the work or result is not your work so you might understand the basics and structure of the work thereby making it difficult to implement the catching system.
## Production Bug at 2 AM: 
No, you cannot debug a code you don’t fully understand because you don’t know the basic strures to which the code is build, hence debugging the code will be impossible. 
## New Tech with little Documentation: 
If you never learned to read docs and experiment, it will be practically impossible to cope with the speed of the tech because you need to activate the skills of reading available materials and experiment them by practicing to catch up with the speed of the technology. 

# Write a paragraph: How does using AI fairly now prepare you for these scenarios?
Using AI fairly prepares you for the scenarios in a way that you have adequate knowledge and also have develop a problem-solving skills which enables you handles any challenges or problem at hand with the skills you have acquired.

# Part F: Building Irreplaceable Skills
## Rate yourself 1–5 and write an improvement plan for your lowest area:
| Skill | Rating | Improvement Plan |
| --------------------- | --- | ------- |
| Problem Decomposition | 3/5 | I will Continue to practice breaking problems into small steps for better understanding before coding. |
| Systems Thinking | 2/5 | I will Practice tracing how data flows between functions and modules in small projects |
| Critical Evaluation | 2/5 | I will continue to review my code after writing it and compare different possible approaches to the code. |
| Debugging Mindset | 2/5 | I will Practice debugging without AI by using print statements,logs, and test cases frequently. |
| Conceptual Understanding | 3/5 | I will spend more time reading documentation and understanding concepts deeply. |
## Lowest-rated skills: Debugging Mindset, Systems Thinking, Critical Evaluation
## Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

I will spend more time to debug my own code manually using print statements and test cases instead of asking AI what is wrong.

I will draw diagrams of how functions and modules in my programs interact to improve systems thinking.

I will review and refactor my past code to check for mistakes, inefficiencies, and better approaches. 

