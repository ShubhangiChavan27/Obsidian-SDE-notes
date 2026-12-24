Sometimes yes, but not always. It depends on the interviewer and the company.

**What usually happens**

- In most interviews, a correct solution with good complexity is enough. Either recursive or iterative is accepted.
- Some interviewers ask a follow-up: "Can you write the other version?" This is more common for DFS, tree traversal, and graph problems.
- If you write recursive code, the follow-up is more often "What if the graph is very deep? Can you make it iterative?" This is because recursion can cause **stack overflow** when the depth is very large (for example, 10^5 or more cities in one long chain).
- If you write iterative code first, interviewers ask for the recursive version less often. But they may ask you to explain how the two versions are related.

**What I suggest for your preparation**

1. **Learn the recursive version first.** It is shorter, easier to write under pressure, and easier to explain.
2. **Also know the iterative version.** You should be able to say: "The recursive call becomes a push on a stack, and the function body becomes a while loop."
3. **Know when to choose each:**
    - Recursive: when the depth is small and you want clean, short code.
    - Iterative: when the depth can be very large, or when the interviewer asks to avoid recursion.
4. **Say the trade-off aloud in the interview.** For example: "I will use recursion for clarity. If depth can be large, I can convert it to iterative with an explicit stack." This shows that you understand both, and many interviewers will be satisfied with this answer without asking you to code the second version.

**Short answer:** Be ready to write both, but start with the one you can write correctly and explain clearly. For Number of Provinces, the recursive version is a good first choice.