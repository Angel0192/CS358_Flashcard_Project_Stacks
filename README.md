Flash Card Application Final Project
Angel, Gabe, Cooper, Brendan
 

Overview
The Flash Card Application is a Windows Forms-based educational tool developed in C#. Its main purpose is to help users memorize terms and definitions with flashcards. Users can navigate through cards, flip them to reveal definitions, add new flashcards, and remove ones they no longer need. The application is simple, easy to use, and designed to demonstrate the principles of Object-Oriented Programming in a user interface environment.
 

Purpose of the Application
Studying through repetition is a proven learning technique. Flashcards facilitate this by enabling active recall and self-testing. This application replicates physical flashcards in a digital environment, with the added flexibility of managing your own custom study materials.
Key use cases:
• Creating custom vocabulary lists
• Preparing for exams that involve key term memorization
 

How It Works

The program launches a Windows Form where users interact with buttons and text fields. Flashcards are stored in memory using a Linked List. Each card has two sides:

• Side 0: The term
• Side 1: The definition
The user can:

• Flip a card to switch between the term and the definition
• Navigate to the next or previous card
• Add a new flashcard or remove using the input fields
 
Object-Oriented Programming Concepts Utilized
This application showcases several core Object-Oriented Programming and foundational computer science principles. Below is a breakdown of the concepts that are currently implemented in the project:
Event-Based Programming
The application is built using event-driven techniques provided by the Windows Forms framework. User actions like clicking buttons (e.g., Next, Flip, Add) trigger event handlers that execute specific functions.
Example:
private void NextBtn_Click(object sender, EventArgs e)
{
   Flash_Card_Index++;
   Flashcard.Text = flashcards[Flash_Card_Index, Flash_Card_Face];
}
Each event method responds to a specific UI control event, making the application interactive and responsive.
