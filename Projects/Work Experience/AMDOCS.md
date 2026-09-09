Project Description : Worked on configuring and verifying telecommunications pricing and rating logic using Amdocs RLC and Turbo Charging simulations for prepaid and postpaid services.

Responsibilities: 
1. **Configured Service Parameters:** Selected and updated service parameters, service packages, pricing options and rating logic in RLC based on business requirements.
    
2. **Executed and Verified Charging Scenarios:** Executed simulated real-time charging scenarios using the C++-based Turbo Charging (TC) engine and verified the configuration results against expected charging behavior.
    
3. **Managed Test Data:** Used Oracle SQL Developer to prepare, reset and verify controlled test-subscriber data, including subscriber ID, customer type, service type, package assignment, balance and usage amount, using `SELECT`, `INSERT`, `UPDATE`, `DELETE`  queries.
    
4. **Debug and Validate:** Reviewed charging results and troubleshot data or configuration issues by checking test-subscriber data, package mappings and RLC parameter settings.
    
5. **Collaborated:** Collaborated with team members and the testing team to support timely defect resolution and closure.

### RLC vs TC

- **RLC (Rating Logic Configurator)**
    - Configure service parameters
    - Configure pricing options
    - Configure packages
    - Configure rating logic
- **Turbo Charging (TC)**
    - Executes the configured rating logic
    - Simulates charging behavior
    - Does **not** perform validation; **you** validated the results

---

### Pricing vs Tariff vs Rating Logic

- **Package** → Customer's plan or bundle
- **Pricing** → Monetary rate (e.g., ₹1/min, ₹0.10/MB)
- **Tariff** → Charging plan/rate configuration that contains pricing and applicable conditions
- **Rating Logic** → Rules deciding **how and when** pricing is applied (package eligibility, free units, priority, discounts, etc.)

---

### Test Database

SQL database contained controlled **test-subscriber data**, such as:

- Subscriber ID
- Customer type
- Service type
- Package assignment
- Balance
- Usage amount

Charging logic was **not** stored in SQL—it was configured in **RLC**.

---

### Debug Flow

Your debugging process was:

1. Execute charging scenario in TC
2. Review charging result
3. Query test-subscriber data using SQL
4. If mismatch:
    - Check subscriber/test data
    - Check RLC configuration
5. Fix issue
6. Re-run scenario

---

# Interview Answer: "Did you write C++ code?"

Recommended answer:

> "No. My responsibility was to configure service parameters, pricing rules, and rating logic in RLC, execute the logic using the C++-based Turbo Charging engine, and verify charging results through SQL. My C++ and OOP knowledge helped me understand the charging flow and investigate issues logically, but I did not modify the TC engine's C++ source code."