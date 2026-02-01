# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**
- **Accessibility** is the usability of applications for people with increased needs. 
- This matters as we want our programs to able to be available to *all* people regardless of their needs, and avoid legal complications with failing to do so.
- For example, labels in our HTML add more accessibility by allowing screen readers to read the label and understand what the input is for, and also allow us to use the `for` attribute so the label can be connected to the input for people who may not be able to click on the input itself.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**

- The `for` attribute is to specify **which element** the label is connected to.
- The `name` attribute specifics a name for the label and input, and can be used as **a name for the data that is stored** when the form is submitted.
- The `id` attribute allows us to **connect an input to the label** using the `for` attribute in the label and having them match exactly. 

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**

- We use specific input types since different input types will have **different acceptable inputs**. For example, `type=number` will only accept numbers.
- The advantage of this is preventing the wrong input types when the form is submitted as that could cause issues with functionality.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**

- One example of a web application that uses a form is a **movie ticket website**. First, you would have to input which movie and when you would like to see it and which seats you would like. After, you choose the type of tickets you would like (Adult, Child etc.) and provide your payment information like your card number and name. Once you submit this, your payment information is used to charge your card, and the information on your tickets is sent to the movie theater to reserve the seats that date.