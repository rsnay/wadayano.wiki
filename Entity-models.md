```
option {
  id: number,
  itemId: number,   //this is the simplest way, but won't allow easy recycling of distractors.
  text: string, //e.g. "Riboflavin"
  isCorrect: boolean
}

item {
  id: number,
  prompt: string, //e.g. "Which of the following is not included in the B Vitamin complex?"
  options: Option[]
}

quiz {
  id: number,
  title: string, //e.g. "Micronutrients"
  items: Item[],
  isGraded: boolean //i.e. does this quiz return a grade via LTI?
}

attempt {
  userId: number,
  itemId: number,
  selectedOption: optionId,
  isCorrect: boolean //for convenience
  isConfident: boolean //i.e. "I'm confident my answer is correct"
  timestamp: number //UTC
}

quizAttempt {
  userId: number,
  quizId: number,
  attempts: Attempt[],
  score: number, // (correct/total)
  confidenceError: number, // sum of forEach(attempt =>  abs(isConfident - isCorrect)); 0 is perfect estimation accuracy
  confidenceBias: number, // sum of forEach(attempt => isConfident - isCorrect); positive == overestimated
  timestamp: number //UTC
}

course {       //LTI login grants access to one course
  id: number,
  quizzes: Quiz[]
}

user {
 id: number,
 role: string //"instructor" | "student"
}
```