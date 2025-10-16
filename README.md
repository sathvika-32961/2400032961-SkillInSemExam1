// StudentForm.js
import React, { useState } from 'react';

function StudentForm() {
  const [name, setName] = useState('');
  const [age, setAge] = useState('');
  const [sClass, setSClass] = useState(''); // Renamed 'class' to 'sClass' to avoid keyword conflict

  const handleSubmit = (event) => {
    event.preventDefault(); // Prevent default form submission behavior
    console.log('Student Data:', { name, age, class: sClass });
    // Here you would typically send this data to a backend or handle it as needed
    alert(`Student ${name} submitted!`);
    // Optionally, clear the form:
    setName('');
    setAge('');
    setSClass('');
  };

  return (
    <div>
      <h1>Student Registration Form</h1>
      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="name">Name:</label>
          <input
            type="text"
            id="name"
            value={name}
            onChange={(e) => setName(e.target.value)}
            required
          />
        </div>
        <div>
          <label htmlFor="age">Age:</label>
          <input
            type="number"
            id="age"
            value={age}
            onChange={(e) => setAge(e.target.value)}
            required
          />
        </div>
        <div>
          <label htmlFor="sClass">Class:</label>
          <input
            type="text"
            id="sClass"
            value={sClass}
            onChange={(e) => setSClass(e.target.value)}
            required
          />
        </div>
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
export default StudentForm;
