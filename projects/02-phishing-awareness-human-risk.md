# 02 — Phishing Simulation Design & Human Risk Analysis

**Track:** GRC / Security Awareness · **Source lab:** M2S1L5 · **Artefacts:** simulated email, HTML/CSS email and landing page, analytical report

## Objective
Design and analyse a simulated phishing scenario and identify the human, procedural, and technical controls that could reduce the risk of credential disclosure.

## Scenario
The exercise designed a fraudulent email impersonating internal IT support. The pretext was a migration to a new management portal, with a 24-hour deadline and a warning that access to services could be affected. The scenario was intentionally constructed to combine perceived authority, brand familiarity, workplace context, and time pressure.

## Artefacts documented
- Prompt and simulated email content.
- HTML version of the communication.
- HTML landing page designed to resemble a login portal.
- CSS/JavaScript files associated with the exercise.
- Analytical report explaining why the message could appear credible and identifying warning signs.

## Phishing indicators and control mapping

| Indicator | Scenario manifestation | Relevant control |
|---|---|---|
| Artificial urgency | 24-hour deadline and service interruption warning | Verification procedures and awareness |
| Impersonation | Fake IT support identity and familiar brand reference | Independent identity verification |
| Deceptive domain | Visually similar domain using character substitution | Domain checks and email/web protections |
| Sensitive data request | Credentials and personal/banking information requested | Data minimisation; never submit credentials through unsolicited links |
| Errors and inconsistencies | Spelling and naming inconsistencies | Contextual awareness; multiple-signal assessment |
| Sender authenticity | Helpdesk-like sender address | SPF, DKIM, DMARC and independent verification |

## GRC interpretation
The scenario illustrates how social engineering can create account-compromise, unauthorised-access, fraud, operational, and reputational risks. Relevant safeguards include:
- Clear policies for IT change notifications and credential handling.
- Out-of-band verification using known official contact channels.
- MFA, least privilege, and rapid session/credential revocation procedures.
- Email authentication and anti-phishing protections.
- Easy employee reporting channels and practical awareness training.
- For any real campaign: documented authorisation, scope, privacy safeguards, and aggregate metrics; never collect real passwords.

## Outcome and relevance
The work connects a simulated threat to risks, controls, expected user behaviour, and possible awareness measures. It is relevant to GRC, security awareness, human-risk management, and preventive-control analysis.

## Evidence and limitations
The source documents scenario design, HTML artefacts, and analysis. It does **not** prove that an email was sent to real employees, that the landing page was published online, that credentials were collected, or that click/reporting rates were measured. The portfolio makes no such claims.

**Skills evidenced:** phishing indicator analysis · social-engineering awareness · human-risk assessment · preventive controls · SPF/DKIM/DMARC awareness · HTML/CSS artefact review · GRC reporting.
