```
option {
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
  items: Item[]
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