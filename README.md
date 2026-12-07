# Password Change API

This is a FastAPI classroom exercise for building `PUT /users/{user_id}/password`.

The endpoint accepts a current and new password, verifies the current password, hashes the new password with bcrypt, updates the MySQL user record, and returns a success message.

Run locally with:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```
