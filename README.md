# civicpulse-online
CivicPulse — AI Public Grievance Pattern, Root-Cause & Prevention Platform

CivicPulse is an AI-powered municipal & government grievance intelligence portal designed to identify recurring complaint patterns, uncover underlying service-delivery root causes, and prevent complaints from recurring — while giving citizens a simple, accessible portal to file complaints with full address details.

Problem Statement

Municipalities and public grievance portals (like 311 / CPGRAMS) receive thousands of unstructured citizen complaints every month. Standard systems close tickets one by one without recognizing that differently worded complaints at nearby addresses stem from the same systemic failure (e.g., missed storm-drain GIS entries, unshielded LED driver batches, or un-flushed water mains), causing the same problems to repeat endlessly.

Solution Overview

CivicPulse closes the loop across three pillars:

Simple Public Complaint Portal — Any citizen can submit a complaint with Name, Mobile No., State, District, Full Address, Complaint Option, and Problem Description, receiving an instant Tracking ID and AI triage receipt.
Recurring Pattern & Root-Cause AI Engine — Uses scikit-learn TF-IDF + cosine centroid matching and State/District street-corridor matching (plus optional Gemini 3.8 Flash via the Interactions API) to cluster related complaints, flag early-warning surges, and diagnose process/vendor/policy blindspots.
Recurrence Prevention Lab — Lets officials simulate and deploy 3-tier preventive directives (Immediate, Operational, Structural), track projected monthly complaint reduction & cost avoidance, and generate SOP memos & proactive citizen SMS notices.

link of my project = "https://scintillating-pika-79f680.netlify.app"
