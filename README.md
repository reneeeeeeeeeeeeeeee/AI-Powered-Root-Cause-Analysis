# AI-Powered Root Cause Analysis

![AI-Powered Root Cause Analysis Title Image](assets/ANKE.png)

This repository documents an early proof of concept from December 2023 for AI-powered root cause analysis in customer service contexts.

It was my first custom AI model project and a self-learning project completed within one month, capturing the initial idea, experimentation, and application structure behind a system intended to predict likely root causes from customer contact drivers and related business context.

The repository should be understood as a historical PoC, portfolio artifact, and source of inspiration for future iterations rather than a production-ready application.

## Project Idea

The core hypothesis behind this project was:

Customer service teams often see recurring complaints first, but they usually do not have enough visibility into the deeper operational causes behind those complaints. If a model could learn patterns between contact drivers and known root causes, it could help surface likely underlying problems earlier.

The goal of the PoC was therefore to explore whether a custom NLP model could support:

- predicting likely root causes from customer service input
- reducing repetitive complaint loops
- connecting customer-facing symptoms with internal operational issues
- demonstrating how AI could support proactive service improvement

## What Is Included

The repository contains:

- a small Streamlit app with a project summary page and a root cause prediction interface
- a Jupyter notebook documenting parts of the exploratory data work, model experimentation, training flow, and validation logic
- supporting documentation assets in [`assets/documentation/`](assets/documentation/)
- an optional experimental app variant in [`optional/`](optional/) that explores root cause prediction from flowchart or production-process images

Main entry points:

- [`main_app.py`](main_app.py)
- [`app_pages/root_cause_app.py`](app_pages/root_cause_app.py)
- [`app_pages/summary_app.py`](app_pages/summary_app.py)
- [`jupyter_notebooks/RootCausePrediction.ipynb`](jupyter_notebooks/RootCausePrediction.ipynb)

Optional experimental entry points:

- [`optional/main_app.py`](optional/main_app.py)
- [`optional/flow_chart_app.py`](optional/flow_chart_app.py)

The optional flowchart version was an early experimental extension of the original idea: instead of only entering a customer contact driver as text, the app explored whether a flowchart or production-process image could be used as an input signal for root cause prediction. In its current form, this works through text extraction from the uploaded image with OCR and then applies the text-based prediction flow. Conceptually, the same direction could be expanded further with deeper image recognition, where visual structure, process steps, symbols, and production context are interpreted directly rather than relying primarily on extracted text.

## Additional Documentation

For a broader project cross-section, see the PDF overview:

- [`assets/documentation/model_analysis.pdf`](assets/documentation/model_analysis.pdf)

This document provides an additional snapshot of the model work and supporting analysis from the project.

## App Screenshots

The repository also includes screenshots from the original application and related PoC analysis.

Selected views from the app:

![Retail app view](assets/documentation/retail.png)

![Fashion app view](assets/documentation/fashion.png)

![Banking app view](assets/documentation/banking.png)

![Marketing app view](assets/documentation/marketing.png)

![Telecommunication app view](assets/documentation/telecommunication.png)

Additional project analysis visuals:

![Testing view](assets/documentation/testing.PNG)

![Underrepresented classes analysis](assets/documentation/underrepresented1.png)

## What Is Not Included

Some important project components are intentionally not part of this repository:

- trained model artifacts
- the original dataset
- a fully reproducible end-to-end training and inference setup

The trained models are not included for cost and repository-size reasons. The dataset is also not included. Parts of the dataset structure and approach are described in the notebook, but the full training assets are not available in this repo.

## Dataset Approach

The dataset used for this project was synthetic.

Since there was no real-world dataset available for the kind of root cause mapping this project aimed to explore, I created my own dataset. That decision was also aligned with common data science practice when realistic production data is unavailable, inaccessible, or unsuitable for sharing.

The synthetic dataset was created based on:

- A decade of experience in customer service
- domain knowledge of recurring customer contact drivers and underlying issues
- patterns observed across industries I worked in directly or knew well through my network
- publicly available help center structures used as inspiration for realistic categories, issue types, and service contexts

The dataset was therefore not intended as a copy of any specific company's internal data. It was a synthetic, experience-informed approximation created to test the feasibility of the root cause prediction concept.

## Help Centers Used For Inspiration

The following public help centers informed the construction of the synthetic dataset:

- https://en.zalando.de/faq?_rfl=de
- https://en.aboutyou.de/h?force-language=1
- https://www.hellofresh.com/about/faq
- https://www.amazon.com/gp/help/customer/display.html?nodeId=202040870
- https://www.kaufland.de/help/marketplace/
- https://www.rewe.de/service/fragen-und-antworten/
- https://www.walmart.com/help
- https://help.salesforce.com/s/products/service?language=en_US
- https://knowledge.hubspot.com/
- https://support.zendesk.com/hc/en-us
- https://support.pipedrive.com/en
- https://help.surveymonkey.com/en/
- https://support.stripe.com/
- https://support.checkout.com/hc/en-us
- https://help.revolut.com/de-DE/business/help/
- https://help.sap.com/docs/
- https://www.sw.siemens.com/en-US/support-services/
- https://www.bosch.com/contact/
- https://www.tesla.com/support
- https://geschaeftskunden.telekom.de/hilfe-und-service
- https://support.n26.com/en-eu
- https://www.comdirect.de/cms/fragen-und-antworten.html

## Current State

This repository is not intended to represent a fully runnable production system in its current form.

The app code still reflects the original PoC structure and expects local model artifacts that are not stored in the repository. As a result, the prediction page should be viewed primarily as a reference implementation of the original interface and inference flow.

## Technical Approach

The PoC combined:

- `Streamlit` for the UI layer
- `DistilBERT` for sequence classification
- `scikit-learn` components such as label encoding
- domain-specific categorical context such as business type, specialization, and product category

In the original Streamlit prediction page, the dropdowns provided business-context framing for the user interface. The actual model inference was driven by the free-text contact driver input submitted by the user, not by hard-coded mappings from the dropdown selections.

The notebook captures the exploratory workflow behind this approach, including parts of the data preparation and model reasoning that informed the application.
