# 🪢 Hangman Game – Python & Tkinter

## 📌 Overview  
The **Hangman Game** is a Python desktop application that challenges the player to guess a randomly chosen word one letter at a time.  
It features an interactive **Tkinter GUI** with clickable letter buttons, **Pygame sound effects**, score tracking, and a visual hangman drawing that progresses with wrong guesses.  

The game includes:  
- Start screen with logo and background music  
- Instructions screen before gameplay  
- Score tracking and win/loss detection  
- Real-time letter reveal for correct guesses  
- Play Again or Exit option after the game ends  



## 🔄 Game Flow  
1. **Start Screen** – Displays game title/logo and a "Start Game" button.  
2. **Instructions Screen** – Shows how to play the game.  
3. **Gameplay** – Player guesses letters via clickable buttons.  
4. **Result Screen** – Win or lose message with image and sound.  
5. **Replay or Exit** – Player chooses to play again or exit.  



## ⚙️ Implementation Details  

### 📚 Libraries Used  
- **Tkinter** – GUI components and layout  
- **Pygame** – Sound effects and background music  
- **Random** – Random word selection from file  
- **PhotoImage** – Display images in Tkinter  
- **Messagebox** – Pop-up prompts and alerts  

### 🔧 Model & Processing Steps  
1. Load required images and sound files.  
2. Display **Start Screen** with background music.  
3. Show **Instructions Screen** before gameplay.  
4. Randomly select a word from `words.txt`.  
5. Display the hidden word as underscores.  
6. Create clickable letter buttons for guesses.  
7. On each guess:  
   - **Correct guess:** Reveal letter(s) and play correct sound.  
   - **Wrong guess:** Update hangman image and play wrong sound.  
8. Detect **Win/Loss**:  
   - Win → Show congratulations message, play win sound, increase score.  
   - Loss → Show correct word, play lose sound.  
9. Ask player if they want to play again.  



## 📊 Game Rules  
- You have **6 wrong attempts** before losing.  
- Correct guesses reveal letters in the word.  
- Score increases with each win.  
- If all letters are guessed before max attempts, you win.  



## 🛠 Output Metrics  
- **Score:** Tracked across rounds.  
- **Win/Loss Result:** Displayed after each game.  
- **Visual Hangman Progress:** Updates with wrong guesses.  


## 🚀 Future Enhancements  
- Add difficulty levels (easy/medium/hard).  
- High score tracking.  
- Multiplayer mode.  
- Allow custom word lists.  



## ⚠️ Disclaimer  
This game is developed for **educational and entertainment purposes** only.
