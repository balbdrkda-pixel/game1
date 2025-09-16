import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Input } from "@/components/ui/input";

export default function NumberGuessGame() {
  const [target, setTarget] = useState(() => Math.floor(Math.random() * 20) + 1);
  const [guess, setGuess] = useState("");
  const [history, setHistory] = useState([]);
  const [attempts, setAttempts] = useState(0);
  const [gameOver, setGameOver] = useState(false);

  const handleGuess = () => {
    if (gameOver || !guess) return;
    const num = parseInt(guess);
    let response = "";

    if (num === target) {
      response = `You guessed ${num}. Correct! You win! 🎉`;
      setGameOver(true);
    } else if (num < target) {
      response = `You guessed ${num}. Too low.`;
    } else if (num > target) {
      response = `You guessed ${num}. Too high.`;
    }

    const newHistory = [...history, { user: guess, ai: response }];
    setHistory(newHistory);
    setGuess("");
    setAttempts(attempts + 1);

    if (attempts + 1 >= 5 && num !== target) {
      setHistory([...newHistory, { user: "", ai: `Out of tries! The number was ${target}. You lose.` }]);
      setGameOver(true);
    }
  };

  const resetGame = () => {
    setTarget(Math.floor(Math.random() * 20) + 1);
    setGuess("");
    setHistory([]);
    setAttempts(0);
    setGameOver(false);
  };

  return (
    <div className="flex flex-col items-center justify-center min-h-screen p-6 bg-gray-100">
      <Card className="w-full max-w-md shadow-lg rounded-2xl">
        <CardContent className="p-6 space-y-4">
          <h1 className="text-2xl font-bold text-center">Number Guessing Game</h1>
          <div className="h-64 overflow-y-auto border p-3 rounded-md bg-white">
            {history.length === 0 && <p className="text-gray-400">Start guessing between 1 and 20...</p>}
            {history.map((h, i) => (
              <div key={i} className="mb-2">
                {h.user && <p className="text-blue-600">You: {h.user}</p>}
                <p className="text-green-600">AI: {h.ai}</p>
              </div>
            ))}
          </div>

          {!gameOver && (
            <div className="flex space-x-2">
              <Input
                type="number"
                value={guess}
                onChange={(e) => setGuess(e.target.value)}
                placeholder="Enter number"
              />
              <Button onClick={handleGuess}>Guess</Button>
            </div>
          )}

          {gameOver && (
            <Button className="w-full" onClick={resetGame}>Restart Game</Button>
          )}
        </CardContent>
      </Card>
    </div>
  );
}
