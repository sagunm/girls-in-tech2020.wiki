Prompt nr. 1: Develop a solution to address the systemic challenges that prevent women of color from receiving Breast Cancer screenings and/or treatment.

Prompt nr. 2: Design a solution to help Breast Cancer patients and caregivers find reliable and credible information with ease.

I did some reading on these systemic challenges and one is that people who have recently migrated to the US or do not speak English well, or come from a different cultural background (maybe where it is difficult to talk about cancer), face difficulty in accessing care. (I am assuming this is a US-centered hackathon)

I checked some sites about breast cancer and some offer information in Spanish, but beyond that, there was not much available.

The project idea is to build an app/site that provides services in different languages - 
[we could build a few languages as prototype - I am Swiss and speak French/German/Italian. Any other languages?] Stephanie - Spanish. Sagun - Hindi

Combining the 2 prompts we are building an app that allows women with limited English skills understand the results from breast cancer screening in their language; and get more information & resources in their languages. We are planning to build a prototype with Spanish, Hindi, and French as example languages.

Resources: on breast cancer in the US and in the home country/language; others resources like health insurance; support communities etc.
Doctor Search by language and/or country: in person options and telehealth (like teladoc app)
Interpreter Search for doctor meetings or other medical services. I think there are some services that provide video chat with interpreters [video remote interpreting - VRI], or a list of available interpreters. (I don't know if the patient finds the interpreter or the medical service provides one).
Chat/Communities by language/country 
Vocabulary of important medical terms related to breast cancer [like mediBabble and similar apps for medical terms]
OCR type solution so one can scan over results page and get a translation. It would be mostly typed materials.
Set of typical questions for the doctor? Similar to apps like Care to Translate but specific to breast cancer. Do we need it to be both ways? How will the doctor answer? 

Technical parts for each point
Collect resources manually and make static page for each language?
Scraping to build a database of oncologists/doctors with language information and then build search function by location and language
Leaving this out for now
Again most likely a static page for each language/country
We can use the BabelNet API to do build a glossary of the main terms connected to Breast Cancer
Google translate API or something similar to do OCR and provide live translation
I am not sure if there are APIs for this or we need to do it manually