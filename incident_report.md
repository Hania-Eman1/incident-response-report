# Incident Final Report

## Executive Summary

An attacker gained unauthorized access to customer PII and financial information through a vulnerability in the company's e-commerce application. Approximately 50,000 customer records were exposed. The estimated direct financial impact was $100,000. :contentReference[oaicite:0]{index=0}

## Timeline

### December 22, 2022
- Employee received an extortion email claiming customer data had been stolen.
- Email was assumed to be spam and deleted. :contentReference[oaicite:1]{index=1}

### December 28, 2022
- Second email received containing sample stolen data.
- Attacker increased ransom demand from $25,000 to $50,000.
- Security team was notified and began investigation. :contentReference[oaicite:2]{index=2}

### December 28–31, 2022
- Investigation focused on identifying attack method and scope of compromise. :contentReference[oaicite:3]{index=3}

## Investigation Findings

### Root Cause
A vulnerability in the e-commerce web application allowed a forced browsing attack. The attacker modified order numbers in purchase confirmation page URLs to access other customers' transaction data. :contentReference[oaicite:4]{index=4}

### Evidence
Web application logs showed thousands of purchase confirmation pages being accessed sequentially by the attacker. :contentReference[oaicite:5]{index=5} :contentReference[oaicite:6]{index=6}

## Impact

- Customer PII exposed
- Financial information exposed
- Approximately 50,000 affected records
- Estimated loss: $100,000 :contentReference[oaicite:7]{index=7}

## Response Actions

- Security team investigated the breach.
- Customers were notified.
- Free identity protection services were offered to affected customers. :contentReference[oaicite:8]{index=8}

## Recommendations

1. Perform routine vulnerability scans.
2. Conduct regular penetration testing.
3. Implement URL allowlisting.
4. Restrict content access to authenticated and authorized users only. :contentReference[oaicite:9]{index=9}
