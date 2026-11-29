# Wordle Clone (React + Vite)

## Run
```
npm install
npm run dev      # open the printed localhost URL
npm run build    # production build
```

## Structure
```
src/
  App.jsx                 state: solutionWord, currentGuess, pastGuesses, gameStatus; input handling
  components/
    GameBoard.jsx         6 rows
    Row.jsx               5 tiles
    Tile.jsx              applies correct / present / absent classes
    Keyboard.jsx          on-screen keys, colour-synced
    Modal.jsx             win / loss dialog (loss reveals the solution)
  utils/gameLogic.js      evaluateGuess (duplicate-letter safe), buildKeyStatuses
  utils/words.js          solution word pool
  styles.css              tile / key colour classes and animations
```

## Notes
- The keydown listener is added in a `useEffect` and removed in its cleanup, so there are no duplicate listeners or render loops.
- Guesses are not checked against a dictionary (the brief only requires A-Z, 5 letters).
- To test the loss modal quickly, temporarily log `solutionWord` in App.jsx and guess wrong six times.

## Video walkthrough checklist (3-5 min)
1. Show the 6x5 empty board and the on-screen keyboard.
2. Type with the physical keyboard; show only letters are accepted and a 6th letter is ignored.
3. Click letters on the virtual keyboard; use Backspace (physical and virtual).
4. Press Enter with fewer than 5 letters: "Not enough letters" toast.
5. Submit a guess: green / yellow / gray tiles, and the keyboard keys change colour to match.
6. Show a duplicate-letter case (e.g. guess a word with a repeated letter).
7. Win: guess the solution, show the success modal and that input is now disabled.
8. Click Play again, then lose: six wrong guesses, show the modal revealing the word.
9. Briefly walk through App.jsx and gameLogic.js.
