# MedBridge
## MedBridge – Medication Redistribution Platform

MedBridge is an AI-powered medication redistribution platform built to reduce medication waste and improve access to essential drugs for underserved communities. The platform connects pharmacies, clinics, and patients to safely redistribute unused medications while ensuring regulatory compliance through pharmacist approval workflows and AI-based document verification.
This project was developed during a hackathon to address the growing issue of medication waste and unequal access to healthcare resources.

## Problem

Every year, large amounts of unused medication are discarded while many patients struggle to afford essential prescriptions. Pharmacies and clinics often lack a streamlined system to redistribute unused but safe medications.

Challenges include:

Verifying prescription authenticity
Ensuring regulatory compliance
Matching patients with nearby participating clinics
Managing pharmacist approval workflows

MedBridge addresses these challenges using AI verification, geospatial matching, and secure workflows.

## Solution

MedBridge provides a centralized platform where:

Pharmacies can list unused medications available for redistribution.
Patients can search and reserve medications through nearby clinics.
Pharmacists verify prescriptions before approval.
AI models authenticate prescriptions and IDs to prevent fraud.

## Key Features
AI Prescription & ID Verification
- Integrated Groq Vision LLMs (Llama-4-Scout-17B) for document authentication.
- Sequential validation pipeline:
Prescription validation
- Patient ID verification
- Cross-checking prescription details
- Helps prevent fraudulent submissions.
Pharmacist Approval Workflow
- Pharmacists review AI-verified documents before approving medication redistribution.
- Ensures regulatory compliance and safety.
Geospatial Clinic Matching
- Implemented a Haversine distance algorithm to locate the nearest participating clinics.
- Uses HRSA healthcare datasets to identify clinic locations and healthcare resources.
Patient Reservation Tracking
- Patients can reserve medications through the platform.
- Real-time reservation status and clinic pickup tracking.
Medication Listing System
- Pharmacies can upload available medications for redistribution.
- Inventory management and approval workflows ensure safe handling.

## System Architecture
- User uploads prescription and ID.
- AI verification pipeline authenticates documents.
- Pharmacist reviews and approves request.
- Geospatial engine matches patient with nearest clinic.
- Patient reserves medication and tracks pickup.

