# CISC121-Project
CISC121 Final project - Scholarship shortlist ranker using merge sort

#Title: Scholarship Shortlist Ranker

##This application helps a scholarship committee rank applicants from highest to lowest overall score (made on a 0-100 scale) and display both a Top N shortlist (user decides number) and the full ranked list. Each applicant is evaluated on a 0-100 scale which uses a weighting of 50% GPA (0.0-4.0 scale), 30% Essay Score (0-100 scale), and 20% Volunteer Hours (but it is capped at 100 hours so extreme hour counts do not skew results, someone with extremely high volunteer hours does not automatically rank higher than high academic applicants).


##This project uses Merge Sort (with a separate merge helper function) to sort applicants in descending order by their calculated score. Merge Sort fits this problem because it guarantees O(nn) time complexity even on worst-case inputs, remains stable when two applicants have tied scores, and naturally breaks sorting into clear split, compare, and merge steps that are easy to follow for the user. Preconditions and Input Rules: Each input line must contain four comma-separated values: Name, GPA, Volunteer Hours, Essay Score, with Name non-empty, GPA between 0 and 4, Volunteer Hours 0, and Essay Score between 0 and 100. Top N must be an integer 1. 


## Demo (Screenshots attached)

## Flowchart: (attached as image)
Decomposition: The program separates responsibilities into clear functions: calculate_score computes the weighted score, read_applicants parses user input, merge_sort and merge perform divide-and-conquer sorting and record steps for user, make_table formats tables, and run_app connects everything to Gradio.
Pattern Recognition: Splitting a list at its midpoint until sublists have 0 or 1 item repeats at every recursion, and merging two sorted lists always repeats the same pattern of comparing the front elements (left[i] vs. right[j]) and appending any leftovers.
Abstraction: Applicants are represented as simple dictionaries (name, gpa, hours, essay, score), and the UI displays readable step messages and ranked tables while hiding low-level pointer indices (i, j).
Algorithm Design: Gradio collects applicant text and a Top N number, passes them to run_app, validates inputs with ValueError messages, runs Merge Sort to rank applicants high to low, and renders the Top N shortlist and full ranking table.


## Steps to run: Download Github repository, install Gradio (require python 3.10 or higher), run app.
Requirements.txt - gradio, python 3.10

##

## Testing (Gemini AI was used for this testing, attached as screenshot)

## Author: Dominic Coombs
Acknowledgment: Built with Python and Gradio. I used AI for help on simplifying/efficiency on my draft and for testing edge cases (and generating my sample input used in the code) after showing it the project guideline and algorithm (table of testing was done by AI). I also used the Gradio webpage to learn how to make an interface (https://gradio.app/guides/quickstart), and code academy for a refresher and to study merge sort (https://www.codecademy.com/article/merge-sort-in-python).
