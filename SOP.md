# 📘 Standard Operating Procedure (SOP)
## Database Version Control, Review, and Deployment Workflow

---

## 1. Purpose
This SOP establishes a complete, standardized, and secure workflow for managing database schema changes across all environments (Development, QA, Production).  
It ensures that every SQL change—tables, stored procedures, functions, views, or structural updates—is:

- Version-controlled  
- Reviewed  
- Auditable  
- Safely deployed  
- Easy to revert  

This prevents inconsistencies, reduces production risks, and brings engineering discipline to database management.

---

## 2. Scope
This SOP applies to:

- All developers who modify SQL code  
- Reviewers/Senior Engineers  
- DBAs/DevOps personnel  
- Technical leads responsible for maintaining database quality  

The primary implementation uses **SQL Server Data Tools (SSDT)**.  
The same workflow applies to other DBMS like **MySQL, PostgreSQL, MariaDB, and Oracle** using tools such as Flyway or Liquibase.

---

## 3. Definitions
**SSDT**  
SQL Server Database Project — treats database schema as code.

**Schema Compare**  
A Visual Studio tool that compares the SSDT project with a database.

**Pull Request (PR)**  
A Git workflow step where SQL changes are reviewed before merging.

**Migration Script**  
A versioned SQL script used to apply schema changes (common in MySQL/PostgreSQL workflows).

---

## 4. Roles & Responsibilities

### Developers
- Modify schema in development DB.
- Sync updated schema into SSDT project.
- Fix build issues in SSDT.
- Commit changes to a new Git branch.
- Open a Pull Request (PR).

### Reviewers/Senior Developers
- Review SQL changes for correctness, performance, naming conventions, and risk.
- Approve or request modifications.

### DBAs / DevOps
- Perform deployments to QA and Production.
- Use Schema Compare to generate deployment scripts.
- Maintain deployment audit logs.

---

## 5. Tools Used

### SQL Server
- SQL Server Data Tools (SSDT)  
- Visual Studio  
- Schema Compare  
- SQLPackage  

### Other DBMS
- Flyway (MySQL/PostgreSQL/Oracle/MariaDB)  
- Liquibase  
- Skeema (MySQL)  
- Migra (PostgreSQL schema diff)

Version control system: **Git (GitHub, GitLab, Bitbucket)**.

---

## 6. Policies & Rules

### 🔒 No Direct Changes to Production
No one should manually update schema in the Production database.

### 🧾 All Schema Must Be Version-Controlled
Every update must be synced into the SSDT project and committed to Git.

### 🔍 Mandatory Code Review
Every schema change must go through a Pull Request (PR).

### 📐 SSDT Is the Single Source of Truth
SSDT defines the official database schema.

### 🛡 Changes Only Begin in Development
Developers modify only the Dev database — never QA or Production.

---

## 7. Detailed Procedure

---

### 7.1 Developer Workflow

1. **Modify the shared/local Development DB**  
   - Add/alter tables  
   - Modify stored procedures  
   - Update views or functions  

2. **Use Schema Compare (DB → SSDT Project)**  
   - Bring the schema changes into the project.  

3. **Build the SSDT project**  
   - Ensure no unresolved errors.  

4. **Commit changes**  
   Use meaningful commit messages:
   ```
   feat(db): added Email column to Students table
   fix(db): optimized udspCalculateScore
   ```

5. **Push and create a Pull Request (PR)**  
   The PR must include:
   - Summary of changes  
   - Impact on existing data  
   - Any migration considerations  

---

### 7.2 Reviewer Workflow

1. Review SQL code for:
   - Syntax correctness  
   - Performance impact  
   - Naming conventions  
   - Data safety  
   - Backward compatibility  

2. Approve PR or request changes.

---

### 7.3 Deployment Workflow (DBA/DevOps)

1. Pull the latest master branch.
2. Open Schema Compare:
   ```
   Source = SSDT Project
   Target = Production Database
   ```
3. Validate the deployment script:
   - No unexpected DROP statements  
   - No data loss unless approved  
   - Only PR-reviewed changes appear  

4. Deploy using:
   - Schema Compare (Update)
   - OR Generate Script + run manually
   - OR SQLPackage (automated pipeline)

5. Log the deployment for audit purposes.

---

## 8. Rollback Procedures

Rollback may be required due to unexpected behavior.

### Available rollback options:

1. **Git Revert**
   - Undo the changes in the SSDT project.
   - Redeploy previous state.

2. **Redeploy Previous DACPAC**
   - Directly restores an earlier schema snapshot.

3. **Database Backup Restore**
   - Rarely used; only when other methods fail.

---

## 9. Multi-DBMS Workflow Adaptation
SSDT is specific to SQL Server, but other databases follow the same branch → PR → review → deploy pattern.

### **MySQL**
- Flyway  
- Liquibase  
- Skeema  

### **PostgreSQL**
- Flyway  
- Liquibase  
- migra  

### **Oracle**
- Liquibase  

Each tool maintains versioned migration scripts for reproducible deployments.

---

## 10. Troubleshooting

### Update Button Disabled in Schema Compare?
- The SSDT project did not build successfully.
- Wrong source (folder instead of .sqlproj).
- Duplicate or conflicting objects in destination DB.
- Missing user permissions.
- Unsupported database objects.

### SSDT Build Errors
- Fix only the errors related to your changes.
- Remove orphaned or unused SQL files.

### Schema Drift
Run periodic Schema Compare to detect mismatch between environments.

---

## 11. Compliance Requirements
All team members must follow:

- SQL coding standards  
- Naming conventions  
- Code review policies  
- Deployment logs and approvals  
- Backup-before-deployment rules  

---

## 12. Appendix

### PR Naming Conventions
```
feature/db-add-email-column
fix/db-correct-index
refactor/db-cleanup-procedure
```

### Commit Message Format
```
feat(db): added Email column to Students table
fix(db): optimized stored procedure for performance
refactor(db): simplified schema objects
```

---

**End of SOP**