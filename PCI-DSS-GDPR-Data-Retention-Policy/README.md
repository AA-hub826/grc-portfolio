# Cardholder Data Retention and Disposal Policy: E-commerce Case Study

> Note: This is a training case study completed as part of a GRC course. The organisation and scenario are fictional.

## Scenario
An online retailer was told by its payment partner that 47 customer cards used on its platform had later been used fraudulently elsewhere. The partner required written evidence within 30 days of how the company stores, protects and monitors card data, or it would suspend card payments (85% of revenue). The company was keeping customer card details indefinitely to support one-click reordering.

## What I did
- Drafted a full Cardholder Data Retention and Disposal Policy (7 pages)
- Defined the business justification, purpose and scope, covering every place card data may exist
- Set guiding principles: data minimisation, tokenisation, no storage of sensitive authentication data, defined retention and secure destruction
- Built a retention schedule for card data, transaction records, customer accounts and security logs
- Planned a legacy data purge and quarterly data discovery scans
- Specified secure disposal methods for electronic data, paper and hardware, with a disposal log
- Mapped each policy requirement to PCI DSS v4.0.1 and UK GDPR
- Assigned roles and responsibilities, enforcement measures and a waiver process

## Key decisions
- Replace stored card numbers with payment-provider tokens so one-click reorder still works
- Never store CVV, track data or PINs after authorisation
- Retain transaction records for 6 years (accounting rules) and customer account data for 3 years after last activity (UK GDPR storage limitation)
- No waiver can ever permit storage of sensitive authentication data

## Frameworks
PCI DSS v4.0.1 | UK GDPR

## Document
[View the full policy](Cardholder-Data- Retention-Disposal-Policy.pdf)
