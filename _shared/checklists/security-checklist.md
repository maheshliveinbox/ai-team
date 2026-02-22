# Security Review Checklist

## Authentication & Authorization
- [ ] All protected routes require authentication
- [ ] Role-based access control implemented
- [ ] Session management is secure (httpOnly, secure, sameSite)
- [ ] Password requirements meet minimum standards
- [ ] OAuth providers configured securely

## Input Validation
- [ ] All user inputs validated server-side with Zod
- [ ] File uploads restricted by type and size
- [ ] API rate limiting in place
- [ ] Request body size limited

## Data Protection
- [ ] Sensitive data encrypted at rest
- [ ] PII not logged or exposed in errors
- [ ] Database connections use SSL
- [ ] Secrets stored in environment variables (not code)
- [ ] `.env` files in `.gitignore`

## Infrastructure
- [ ] SSH key-based authentication only
- [ ] Firewall rules configured (UFW)
- [ ] Fail2ban active
- [ ] Regular security updates applied
- [ ] Docker images from trusted sources
- [ ] Non-root users in containers

## Headers & CORS
- [ ] Security headers set (CSP, X-Frame-Options, etc.)
- [ ] CORS configured for specific origins only
- [ ] HSTS enabled
- [ ] Referrer-Policy set

## Dependencies
- [ ] No known high/critical vulnerabilities
- [ ] Dependencies regularly updated
- [ ] Lock file committed
- [ ] Supply chain attack mitigations
