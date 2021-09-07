## REDCap Testing Using Gherkin Syntax

---

### Record Status Dashboard Tests

---


#### **Scenario:** A standard user logs in and expects to see no records exist in Record Status Dashboard

**Given** a standard user logs into REDCap

**And** they visit the **Record Status Dashboard** for **Project ID 1**

**Then** they should see “**No Records Exist**” 


***


#### **Scenario:** A standard user logs in and expects to see records exist in Record Status Dashboard

** Given** a standard user logs into REDCap

**And** they visit the **Record Status Dashboard** for Project ID 1

**Then** they should see “10 Records”

