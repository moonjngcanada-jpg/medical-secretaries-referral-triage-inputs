# Northgate Specialty Clinic Referral Intake Packet

Synthetic input files for a Spidey V5 task in the `medical secretaries` domain.

## License
All files in this package are synthetic and created for this task. They are released under CC0 1.0 Universal / public domain dedication for unrestricted reuse.

## Intended use
Upload the 12 task input files to Spidey or to a public GitHub repository, then paste the prompt from `PROMPT_TO_USE.txt`.

## Input files
- referral_queue_march2026.csv
- patient_contact_log_march2026.csv
- provider_directory.json
- gastroenterology_triage_policy.pdf
- missing_document_tracker.csv
- insurance_prior_authorization_rules.pdf
- appointment_availability_march2026.csv
- fax_cover_sheets_scanned.png
- referral_letter_batch.docx
- clinic_workflow_guide.pptx
- previous_month_referral_summary.csv
- patient_message_templates.docx

## Why this can stump a model
The task requires cross-file reconciliation, source hierarchy, image extraction from the fax scan, policy-based urgency assignment, insurance authorization logic, realistic slot matching, and five output deliverables.
