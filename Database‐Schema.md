# Database Schema (NOT FINISHED!)

## Entity Relationship Diagram
Do we have an entity relationship diagram to put here? (yikes)

## Tables

### transactions
| Column Name | Type | Description |
|-------------|------|-------------|
| id | BIGINT | Primary Key |
| transaction_date | DATE | Date of transaction |
| amount | DECIMAL(10,2) | Transaction amount |
| department_id | BIGINT | Foreign key to departments |
| category_id | BIGINT | Foreign key to categories |
| is_compliant | BOOLEAN | Tax compliance flag |

later on we will add more tables as we progress through iteration phases!


## Relationships
- One Department has Many Transactions
- One Category has Many Transactions