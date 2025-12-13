
const form = document.getElementById("contactForm");
const statusBox = document.getElementById("formStatus");

function capitalizeFirstLetter(value) {
  const v = value.trim();
  if (!v) return "";
  return v.charAt(0).toUpperCase() + v.slice(1).toLowerCase();
}

function setError(id, message) {
  const el = document.getElementById(id);
  el.textContent = message;
}

function clearErrors() {
  const errorIds = [
    "firstNameError", "lastNameError", "cityError",
    "zipError", "emailError", "messageError"
  ];
  errorIds.forEach(id => setError(id, ""));
  statusBox.textContent = "";
  statusBox.classList.remove("success");
}

form.addEventListener("submit", (e) => {
  e.preventDefault();
  clearErrors();

  let isValid = true;

  const firstName = document.getElementById("firstName");
  const lastName  = document.getElementById("lastName");
   const city      = document.getElementById("city");
  const zip       = document.getElementById("zip");
  const email     = document.getElementById("email");
  const message   = document.getElementById("message");

  // proper name
  firstName.value = capitalizeFirstLetter(firstName.value);
    lastName.value  = capitalizeFirstLetter(lastName.value);
  city.value      = capitalizeFirstLetter(city.value);

  // Basic required checks
  if (!firstName.value) { setError("firstNameError", "First name is required."); isValid = false; }
  if (!lastName.value)  { setError("lastNameError", "Last name is required."); isValid = false; }
  if (!city.value)      { setError("cityError", "City is required."); isValid = false; }
  if (!message.value.trim()) { setError("messageError", "Message is required."); isValid = false; }

  // zipcode
  const zipPattern = /^\d{5}(-\d{4})?$/;
  if (!zipPattern.test(zip.value.trim())) {
    setError("zipError", "Enter a valid ZIP (12345 or 12345-6789).");
    isValid = false;
  }

  // Email 
  const emailPattern = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
  if (!emailPattern.test(email.value.trim())) {
     setError("emailError", "Enter a valid email (you@example.com).");
    isValid = false;
  }

  if (!isValid) {
     statusBox.textContent = "Please fix the errors below and try again.";
        return;
}

  //
  statusBox.textContent = "Success! Your message is being sent.";
  statusBox.classList.add("success");
  form.reset();
});
