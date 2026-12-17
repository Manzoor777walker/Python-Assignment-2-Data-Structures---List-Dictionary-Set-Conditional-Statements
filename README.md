# Python-Assignment-2-Data-Structures---List-Dictionary-Set-Conditional-Statements
This Python assignment covers lists (indexing, slicing, reversing, and summary stats), dictionaries (student score lookups and keys, values, and items), sets (unique items and why index updates fail), and conditional score grading (validating 0 to 10 inputs and printing tier feedback).
## Assignment covers foundational data structures—lists, dictionaries, and sets—along with conditional branching (if, elif, else) to evaluate numeric scores. It moves from basic collection creation and indexing to mutability rules, set algebra, and user-driven decision logic.

 ### Overview
 
1) Lists (age_list, name_list): Focuses on ordered, mutable sequences. I create integer and string lists, apply mutating methods (append, insert, remove, pop, extend, sort(reverse=True)), run built-in aggregations (max, min, sum), and practice indexing and slicing (including reverse slicing [::-1]).
2) Dictionaries (student_marks): Focuses on key-value mappings (str to 0–100 score). I look up individual values by key, insert new entries, update existing values, and inspect views via keys(), values(), and items().
3) Sets (my_set, set1, set2): Focuses on unordered collections of unique elements.I observe automatic deduplication when initializing from a list with repeated vowels, Also note that index assignment (my_set[4] = 's') raises a TypeError (sets are unordered and do not support positional indexing or item replacement by index), and compute union (| or union()) and intersection (& or intersection()).

## Operators & Conditional Statements: 

Builds a Performance Category Program that reads a score from 0 to 10 (inclusive), classifies it into Above Average (greater than 7), Average (4 to 7 inclusive), or Below Average (less than 4), and prints a tailored feedback message.

  *Sample:Enter your score range(0 to10):  9
          Above Average: Good effort! Keep practicing, there's room for improvement*


          
