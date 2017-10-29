# The Bird View for Modules and their relationship to each other
This is the order for modules and their dependencies:
1. vaseline-basics-parent (Basic classes needed for the framework)
2. vaseline-data-parent (data-related modules i.e. dao implementation)
3. vaseline-business-parent (business layer base modules)
4. vaseline-service-parent (service layer base modules)
5. vaseline-security-parent (security modules)
  5.1. vaseline-security-audit-*
  5.2. vaseline-security-authentication-*
  5.3. vaseline-security-authorization-*
6. vaseline-file-parent
7. 