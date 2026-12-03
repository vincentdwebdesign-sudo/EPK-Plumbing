
const menuToggle = document.getElementById("menuToggle");
const mainNav = document.getElementById("mainNav");

if (menuToggle && mainNav) {
  menuToggle.addEventListener("click", () => {
    const isOpen = mainNav.classList.toggle("open");
    menuToggle.setAttribute("aria-expanded", String(isOpen));
    menuToggle.setAttribute(
      "aria-label",
      isOpen ? "Close navigation" : "Open navigation"
    );
  });

  mainNav.querySelectorAll("a").forEach((link) => {
    link.addEventListener("click", () => {
      mainNav.classList.remove("open");
      menuToggle.setAttribute("aria-expanded", "false");
    });
  });
}

const year = document.getElementById("year");
if (year) {
  year.textContent = new Date().getFullYear();
}

const contactForm = document.getElementById("contactForm");
const formNote = document.getElementById("formNote");

if (contactForm) {
  contactForm.addEventListener("submit", (event) => {
    event.preventDefault();

    if (!contactForm.reportValidity()) return;

    const formData = new FormData(contactForm);

    const name = formData.get("name").toString().trim();
    const email = formData.get("email").toString().trim();
    const service = formData.get("service").toString();
    const message = formData.get("message").toString().trim();

    const subject = encodeURIComponent(`Website inquiry: ${service}`);

    const body = encodeURIComponent(
      `Hello EPK Plumbing,

My name is ${name}.
My email is ${email}.
Service: ${service}

Project details:
${message}

Thank you.`
    );

    if (formNote) {
      formNote.textContent =
        "Your email app should open with the inquiry ready to send. Please review and press Send.";
    }

    window.location.href =
      `mailto:Edsparubrub@gmail.com?subject=${subject}&body=${body}`;
  });
}
