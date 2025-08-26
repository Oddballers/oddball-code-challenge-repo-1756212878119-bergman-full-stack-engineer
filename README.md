# oddball-code-challenge-repo-1756212878119-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Hello Josh! As a Full Stack Engineer, you'll be tasked with contributing to the development of form-related services and features on VA.gov. Your challenge is to implement a simple dynamic form using React. The form should be built in a way that it can generate fields based on a JSON schema and handle data validation. The challenge will assess your understanding of React components, state management, and form handling.

## Requirements
1. Create a React application that includes:
   - A form that dynamically generates input fields based on a provided JSON schema.
   - Validation rules for each field as per the schema (e.g., required fields, specific formats).
   - A submit button that validates the form and logs the form data to the console if valid.
   - Proper error messages displayed next to the respective fields if validation fails.

2. Ensure that your application adheres to WCAG accessibility standards. Use semantic HTML and ARIA attributes where necessary.

3. Write unit tests for your form component using a testing framework of your choice (e.g., Jest, React Testing Library).

## Technical Specifications
- Use React (version 16.8 or higher).
- Utilize functional components and hooks (e.g., useState, useEffect).
- The JSON schema should be in the following format:
    ```json
    {
      "title": "User Registration",
      "type": "object",
      "properties": {
        "firstName": {
          "type": "string",
          "title": "First Name",
          "minLength": 1
        },
        "lastName": {
          "type": "string",
          "title": "Last Name",
          "minLength": 1
        },
        "email": {
          "type": "string",
          "title": "Email",
          "format": "email"
        },
        "age": {
          "type": "integer",
          "title": "Age",
          "minimum": 0
        }
      },
      "required": ["firstName", "lastName", "email"]
    }
    ```
- Use CSS for styling the form (you can choose to use a CSS framework or write your own styles).

## Evaluation Criteria
Your submission will be evaluated based on:
- Correctness: Does the form generate fields correctly as specified in the JSON schema? Are validation rules properly implemented?
- Accessibility: Is the form accessible according to WCAG standards?
- Code Quality: Is the code well-structured, readable, and maintainable? Are appropriate comments provided?
- Testing: Are there adequate tests for the components and functionality?
- User Experience: Is the form user-friendly with clear error messages and instructions?

## Submission Instructions
1. Fork this repository and clone it to your local machine.
2. Implement the dynamic form according to the specifications outlined above.
3. Write tests for your form component.
4. Commit your changes and push them to your forked repository.
5. Submit a pull request with a description of your implementation and any design decisions you made.

## Starter Code
Here are some starter code files to help you get started. Please note that there are bugs in these files that you will need to identify and fix.

**App.js**
```javascript
import React from 'react';
import DynamicForm from './DynamicForm';

const schema = {
  title: "User Registration",
  type: "object",
  properties: {
    firstName: {
      type: "string",
      title: "First Name",
      minLength: 1
    },
    lastName: {
      type: "string",
      title: "Last Name",
      minLength: 1
    },
    email: {
      type: "string",
      title: "Email",
      format: "email"
    },
    age: {
      type: "integer",
      title: "Age",
      minimum: 0
    }
  },
  required: ["firstName", "lastName", "email"]
};

function App() {
  return (
    <div className="App">
      <h1>{schema.title}</h1>
      <DynamicForm schema={schema} />
    </div>
  );
}

export default App;
```

**DynamicForm.js**
```javascript
import React, { useState } from 'react';

const DynamicForm = ({ schema }) => {
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({...formData, [name]: value});
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Validation logic here
    // Log formData if valid
    console.log(formData); // This should only log if valid
  };

  return (
    <form onSubmit={handleSubmit}>
      {Object.keys(schema.properties).map((key) => {
        const field = schema.properties[key];
        return (
          <div key={key}>
            <label>{field.title}</label>
            <input
              type={field.type === 'integer' ? 'number' : 'text'}
              name={key}
              onChange={handleChange}
              required={schema.required.includes(key)}
            />
            {errors[key] && <span>{errors[key]}</span>}
          </div>
        );
      })}
      <button type="submit">Submit</button>
    </form>
  );
};

export default DynamicForm;
```

**DynamicForm.css**
```css
form {
  display: flex;
  flex-direction: column;
}

div {
  margin-bottom: 15px;
}

label {
  font-weight: bold;
}

span {
  color: red;
  font-size: 0.8em;
}
```

Good luck, Josh! We look forward to seeing your solution.