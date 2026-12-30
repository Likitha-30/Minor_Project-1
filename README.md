# Group DNA – WhatsApp Chat Analyzer

## Project Overview
Group DNA is a Python-based WhatsApp Chat Analyzer developed to understand and analyse the messaging patterns and activity of members in a WhatsApp group.
The project uses Python and NumPy to process chat data and generate useful insights about group conversations, individual participation, communication habits, and activity patterns.

## Objectives
- Analyse WhatsApp group conversations.
- Understand the messaging activity of individual participants.
- Identify commonly used words and phrases.
- Study approximate response patterns and inactive periods.
- Identify different messaging personalities based on chat behaviour.
- Present the findings through a simple analytical report.

## Features
The project includes the following analysis:
1. **Group Overview:** Displays the total number of messages, participants, date range, and group activity.
2. **Individual Activity:** Shows the number and percentage of messages sent by each participant.
3. **Activity Heatmap:** Displays messaging activity across different hours of the day.
4. **Popular Words:** Identifies the most frequently used words in the group.
5. **Response Time Analysis:** Calculates approximate time gaps between messages sent by different participants.
6. **Silent Period Analysis:** Identifies periods when group members remain inactive.
7. **Personality Archetypes:** Categorises participants into fun personality types based on their messaging behaviour.

## Technologies Used
- Python
- NumPy
- Google Colab / Jupyter Notebook
The project uses basic Python concepts such as variables, lists, dictionaries, loops, conditional statements, functions, and file handling.

## Project Files
- `GroupDNA_Beginner.ipynb` – Jupyter Notebook containing the step-by-step analysis.
- `groupdna_simple.py` – Python script containing the complete analysis.
- `hostel_bois.txt` – WhatsApp chat dataset used for the project.
- `GroupDNA_Report.pdf` – Final analytical report presenting the findings.

## How to Run the Project
1. Open the Jupyter Notebook in Google Colab.
2. Upload the `hostel_bois.txt` dataset.
3. Run all the notebook cells in order.
4. View the generated analysis and report in the output.
The Python script can also be run separately, provided the dataset is available in the same working directory.

## Limitations
- Response times are approximate gaps between consecutive messages from different participants, not verified direct replies.
- Personality archetypes are assigned using simple rule-based observations and are intended for fun, not scientific personality assessment.
- Popular word results may vary depending on the words excluded during analysis.

## Conclusion
Group DNA demonstrates how basic Python programming and data analysis techniques can be used to turn ordinary WhatsApp conversations into meaningful insights. It provides an overview of group communication, participation, and messaging behaviour.
