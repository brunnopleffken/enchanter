# Enchanter

Enchanter is a lightweight vanilla JS form wizard plugin for Bootstrap 5 — with no dependencies!

![Screenshot 2022-12-02 at 10-41-46 Enchanter](https://user-images.githubusercontent.com/3427344/205306100-7f3c0212-ff7e-495b-9824-01626d69bc69.png)

> [!NOTE]
> This project is still active! The low frequency of updates is because the plugin is extremely stable, and I want to keep it lightweight. Packing it with useless features is not a sign of progress.

## Quick Start

### 1. Installation

Add Enchanter to your `package.json`:

```
npm install @bpleffken/enchanter
```

### 2. Basic Setup

Create your form with three main components:

**Step 1: Create the navigation tabs**
```html
<nav class="nav nav-pills nav-fill" id="nav-tab">
  <a class="nav-link active" id="step1-tab" data-bs-toggle="tab" href="#step1">Step 1</a>
  <a class="nav-link" id="step2-tab" data-bs-toggle="tab" href="#step2">Step 2</a>
  <a class="nav-link" id="step3-tab" data-bs-toggle="tab" href="#step3">Step 3</a>
</nav>
```

**Step 2: Add your form content using the `tab-pane` classes**
```html
<div class="tab-content" id="nav-tabContent">
  <div class="tab-pane fade show active" id="step1">
    <!-- Step 1 content here -->
  </div>
  <div class="tab-pane fade" id="step2">
    <!-- Step 2 content here -->
  </div>
  <div class="tab-pane fade" id="step3">
    <!-- Step 3 content here -->
  </div>
</div>
```

**Step 3: Add navigation buttons**
```html
<button type="button" class="btn btn-secondary" data-enchanter="previous">Previous</button>
<button type="button" class="btn btn-primary" data-enchanter="next">Next</button>
<button type="submit" class="btn btn-primary" data-enchanter="finish">Finish</button>
```

**Complete Example:**
```html
<form action="" method="post" id="registration">
  <!-- Navigation tabs -->
  <nav class="nav nav-pills nav-fill" id="nav-tab">
    <a class="nav-link active" id="step1-tab" data-bs-toggle="tab" href="#step1">Step 1</a>
    <a class="nav-link" id="step2-tab" data-bs-toggle="tab" href="#step2">Step 2</a>
    <a class="nav-link" id="step3-tab" data-bs-toggle="tab" href="#step3">Step 3</a>
  </nav>

  <!-- Form content -->
  <div class="tab-content" id="nav-tabContent">
    <div class="tab-pane fade show active" id="step1">Page 1</div>
    <div class="tab-pane fade" id="step2">Page 2</div>
    <div class="tab-pane fade" id="step3">Page 3</div>
  </div>

  <!-- Navigation buttons -->
  <button type="button" class="btn btn-secondary" data-enchanter="previous">Previous</button>
  <button type="button" class="btn btn-primary" data-enchanter="next">Next</button>
  <button type="submit" class="btn btn-primary" data-enchanter="finish">Finish</button>
</form>
```

### 3. Initialize Enchanter

Add this to your JavaScript file:

```js
// Pass the form's ID attribute as a parameter
const enchanter = new Enchanter('registration');
```

That's it! Your form wizard is now ready to use.

## Advanced Features

### Add form validation

Validate form data before moving to the next step using the `onNext` callback:

```js
const wizard = new Enchanter('registration', {}, {
  onNext: () => {
    // Perform validation here
    if (!someValidationMethod()) {
      return false; // Stay on current step
    }
    return true; // Proceed to next step
  }
});
```

**Example with jQuery Validation Plugin:**

> [!WARNING]
> This example requires [jQuery](https://www.npmjs.com/package/jquery) and [jQuery Validation](https://www.npmjs.com/package/jquery-validation) plugin to be installed. I am currently working on a native solution for validating form fields.

```js
const wizard = new Enchanter('registration', {}, {
  onNext: () => {
    if (!$('#registration').valid()) {
      return false;
    }
  }
});
```

### Hide the Navigation Bar

Hide the step tabs to prevent direct navigation between steps:

```js
// Pass the form ID as the first parameter
const wizard = new Enchanter('registration', {
  hideNav: true
});
```

Use this if you want to enforce sequential step navigation, implement a custom progress bar or create a custom title display.

### Other callbacks

Besides `onNext`, Enchanter provides several other callbacks to hook into the form wizard's lifecycle:

- `onPrevious`: Called when the "Previous" button is clicked.
- `onFinish`: Called when the "Finish" button is clicked.
- `onStepChange`: Called whenever the active step changes.

Example:

```js
const wizard = new Enchanter('registration', {}, {
  onPrevious: () => {
    console.log('Going to the previous step');
  },
  onFinish: () => {
    console.log('Form finished');
  },
  onStepChange: (currentStep) => {
    console.log('Current step:', currentStep);
  }
});
```

## Project status

Enchanter is **battle-tested and ready for production** environments. It has been actively used in production **since 2021** across mission-critical applications by thousands of users every day. This library was developed by me for Sinaxys. Its code was subsequently extracted and made open source for broader use by everyone.

- **[Sinaxys](https://sinaxys.com)** — A healthcare platform handling sensitive data and medical workflows;
- **[ContaExpert](https://www.contaexpert.com.br)** — An accounting software managing financial records, employees and payrolls for thousands of businesses.

Are you using Enchanter in production? Let me know!

## Contributing

Found a bug? Have a suggestion? I'd love to hear from you! Feel free to open an issue or contribute to the project.
