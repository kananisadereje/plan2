# ITPMS (Flask + PostgreSQL)

pip install -r requirements.txt
export DATABASE_URL=postgresql://user:pass@host/itpms SECRET_KEY=<random>
flask --app app init-db # creates tables, views, admin@itpms.local / Admin@123
flask --app app run # dev | production: gunicorn app:app (behind HTTPS, e.g. Render/Railway/VPS)

After updating an existing installation, run `flask --app app init-db` again to apply new idempotent schema changes. The seed includes Revenue offices at woreda/sub-city/city levels alongside ICT offices.

Under **User Management**, admins can add, edit and delete accounts for all roles with name, email, password, role (user, team leader, supervisor, director, admin), department, office and office of working (Expert, Leader or a custom name). A new office and office type can be created inline when adding the account.

**Role Workflow** runs alongside office dispatch: user → team leader → supervisor → director. A recipient in the same office accepts the document, may reply to the sender with a comment, and then sends it to the next role. Editing/deleting/inserting is limited to records created by the same or a lower role (`user < team leader < supervisor < director`); admins are unrestricted and manage accounts.

Admins configure the City → Sub-city → Woreda → Office hierarchy (with office types, administrative offices and the city mayor's office) under **Organization**, then assign each user an office under **User Management**. Roles are user, team leader, supervisor, director and admin. From **Dispatch & Inbox**, the sender picks a destination: a regular woreda office can send to its woreda administrative office or to the same-type sub-city office (e.g. Woreda Revenue Office → Sub-city Revenue Office), a regular sub-city office can send to its sub-city administrative office or to the same-type city office (e.g. Sub-city Revenue Office → City Revenue Office), and administrative offices forward up the administrative chain to the city mayor's office. The receiving actor approves or rejects; approvals advance automatically along the administrative chain. Full routing history is kept per document.
