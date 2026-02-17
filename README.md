# Usage

1. Copy the example env and set your password locally:

   cp .env.example .env
   echo "ANSIBLE_PASSWORD=your_password_here" >> .env

2. Ensure your shell loads the env (zsh):

   export $(grep -v '^#' .env | xargs)

3. Verify connectivity:

   ansible -i inventory/hosts.ini web -m ping

4. Run the playbook:

   ansible-playbook -i inventory/hosts.ini playbook.yml

# Notes

- The inventory file should not contain plaintext passwords.
- The password is sourced at runtime via the ANSIBLE_PASSWORD environment variable.
- The .env file is ignored by Git.
