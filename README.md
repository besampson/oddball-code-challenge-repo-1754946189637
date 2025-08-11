# oddball-code-challenge-repo-1754946189637

# Coding Challenge

## Problem Description
As a Fullstack Engineer, you will be responsible for developing a form management system that integrates with VA.gov. This system will allow users to fill out dynamic forms based on JSON Schema definitions. You will be required to implement features for data validation, form submission, and secure API interactions. Your task is to create a simplified version of this system, focusing on a single form component that can dynamically render based on a provided JSON schema.

## Requirements
1. **Dynamic Form Rendering**: Create a React component that renders a form based on a given JSON schema. The schema will define the fields, their types (e.g., string, number, boolean), and any validation rules.

2. **Data Validation**: Implement basic validation for the form fields based on the schema. Include validation messages for required fields and invalid input.

3. **API Interaction**: Develop a simple API endpoint using Ruby on Rails that accepts the form data. The API should validate the input and return a success or error response.

4. **Accessibility**: Ensure that your form is compliant with WCAG and Section 508 standards. Use appropriate ARIA roles and labels for accessibility.

5. **Testing**: Write unit tests for your React components and the Rails API using appropriate testing frameworks.

## Technical Specifications
- **Frontend**: React (using hooks), JavaScript (ES6+)
- **Backend**: Ruby on Rails (version 6 or higher)
- **Data Format**: JSON for the form schema and submission data
- **Validation Libraries**: Use a library of your choice for form validation (e.g., Yup)
- **Styling**: Use CSS or a CSS framework of your choice to style the form
- **Repository**: The code should be hosted in a GitHub repository with a clear README

### Starter Files
Below are the starter files for your challenge. Please note that there are some intentional bugs in the code that you will need to identify and fix.

#### `form_schema.json`
```json
{
  "title": "Sample Form",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "title": "Name",
      "minLength": 1
    },
    "age": {
      "type": "integer",
      "title": "Age",
      "minimum": 0
    },
    "email": {
      "type": "string",
      "format": "email",
      "title": "Email"
    },
    "subscribe": {
      "type": "boolean",
      "title": "Subscribe to newsletter"
    }
  },
  "required": ["name", "email"]
}
```

#### `FormComponent.jsx`
```javascript
import React, { useState } from 'react';

const FormComponent = ({ schema }) => {
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});

  const handleChange = (event) => {
    const { name, value } = event.target;
    setFormData({ ...formData, [name]: value });
  };

  const validate = () => {
    let validationErrors = {};
    schema.required.forEach((field) => {
      if (!formData[field]) {
        validationErrors[field] = `${field} is required`;
      }
    });
    setErrors(validationErrors);
    return Object.keys(validationErrors).length === 0;
  };

  const handleSubmit = (event) => {
    event.preventDefault();
    if (validate()) {
      // API call
      fetch('/api/submit', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(formData),
      })
      .then(response => response.json())
      .then(data => {
        if (!data.success) {
          setErrors({ api: data.message });
        }
      });
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {schema.properties && Object.keys(schema.properties).map((key) => (
        <div key={key}>
          <label>{schema.properties[key].title}</label>
          <input
            type={schema.properties[key].type === 'boolean' ? 'checkbox' : 'text'}
            name={key}
            onChange={handleChange}
          />
          {errors[key] && <span>{errors[key]}</span>}
        </div>
      ))}
      <button type="submit">Submit</button>
      {errors.api && <span>{errors.api}</span>}
    </form>
  );
};

export default FormComponent;
```

#### `api_controller.rb`
```ruby
class ApiController < ApplicationController
  def submit
    # Simulated validation logic
    if params[:name].blank? || params[:email].blank?
      render json: { success: false, message: 'Name and Email are required.' }, status: :unprocessable_entity
    else
      render json: { success: true, message: 'Form submitted successfully!' }, status: :ok
    end
  end
end
```

## Evaluation Criteria
- **Functionality**: Does the form render according to the JSON schema? Are validations working correctly?
- **Code Quality**: Is the code well-structured, readable, and maintainable? Are best practices followed?
- **Testing**: Are there unit tests for both the React component and the Rails API?
- **Accessibility**: Is the form compliant with accessibility standards?
- **Documentation**: Is the README clear and informative, providing instructions for setup and testing?

## Submission Instructions
1. Fork this repository to your GitHub account.
2. Implement the required features, fix any bugs, and ensure that your solution meets the evaluation criteria.
3. Once complete, submit a pull request to this repository with a description of your changes.
4. Ensure that your code is well-documented and includes instructions on how to run and test your application.

Good luck! We look forward to seeing your solution.