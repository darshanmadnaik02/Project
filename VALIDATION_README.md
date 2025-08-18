# Login and Register Page Validation Implementation

This document outlines the comprehensive validation implementation for login and register pages using regex patterns for both frontend and backend.

## Overview

The validation system has been enhanced with:
- **Frontend Validation**: Using Yup validation schema with custom regex patterns
- **Backend Validation**: Using Jakarta validation annotations and custom validation utilities
- **Real-time Validation**: Immediate feedback to users during form input
- **Comprehensive Error Messages**: Clear and user-friendly error messages

## Frontend Validation

### Validation Utility (`src/util/validation.js`)

A comprehensive validation utility has been created with the following regex patterns:

#### Email Validation
```javascript
// Pattern: ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
export const EMAIL_REGEX = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
```
- Allows letters, numbers, dots, underscores, percent signs, plus signs, and hyphens
- Requires @ symbol and valid domain format
- Minimum 2 characters for TLD

#### Password Validation
```javascript
// Pattern: ^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$
export const PASSWORD_REGEX = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;
```
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number
- At least 1 special character (@$!%*?&)

#### Name Validation
```javascript
// Pattern: ^[a-zA-Z\s]{2,50}$
export const NAME_REGEX = /^[a-zA-Z\s]{2,50}$/;
```
- Letters and spaces only
- 2-50 characters length

#### OTP Validation
```javascript
// Pattern: ^\d{6}$
export const OTP_REGEX = /^\d{6}$/;
```
- Exactly 6 digits

### Login Form Validation (`src/customer/pages/Auth/LoginForm.jsx`)

#### Features:
- Real-time email validation using regex
- OTP format validation (6 digits)
- Disabled buttons until validation passes
- Clear error messages
- Form submission only when all validations pass

#### Validation Schema:
```javascript
const validationSchema = Yup.object({
    email: Yup.string()
        .required('Email is required')
        .test('email-format', getEmailRequirements(), (value) => {
            return value ? isValidEmail(value) : false;
        }),
    otp: Yup.string()
        .when('$isOtpSent', {
            is: true,
            then: (schema) => schema
                .required('OTP is required')
                .test('otp-format', getOtpRequirements(), (value) => {
                    return value ? isValidOtp(value) : false;
                })
        })
});
```

### Signup Form Validation (`src/customer/pages/Auth/SignupForm.jsx`)

#### Features:
- Real-time email validation
- Name validation (letters and spaces only, 2-50 characters)
- OTP format validation
- Conditional validation based on OTP sent status
- Comprehensive error handling

#### Validation Schema:
```javascript
const validationSchema = Yup.object({
    email: Yup.string()
        .required('Email is required')
        .test('email-format', getEmailRequirements(), (value) => {
            return value ? isValidEmail(value) : false;
        }),
    name: Yup.string()
        .when('$isOtpSent', {
            is: true,
            then: (schema) => schema
                .required('Full name is required')
                .test('name-format', getNameRequirements(), (value) => {
                    return value ? isValidName(value) : false;
                })
        }),
    otp: Yup.string()
        .when('$isOtpSent', {
            is: true,
            then: (schema) => schema
                .required('OTP is required')
                .test('otp-format', getOtpRequirements(), (value) => {
                    return value ? isValidOtp(value) : false;
                })
        })
});
```

## Backend Validation

### Validation Utility (`src/main/java/com/emart/util/ValidationUtil.java`)

Enhanced validation utility with comprehensive regex patterns:

#### Email Validation
```java
private static final String EMAIL_REGEX = "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$";
```

#### Password Validation
```java
private static final String PASSWORD_REGEX = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$";
```

#### Name Validation
```java
private static final String NAME_REGEX = "^[a-zA-Z\\s]{2,50}$";
```

#### OTP Validation
```java
private static final String OTP_REGEX = "^\\d{6}$";
```

### Request Classes

#### LoginRequest.java
```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class LoginRequest {
    
    @NotBlank(message = "Email is required")
    @Email(message = "Please provide a valid email address")
    @Pattern(regexp = "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$", 
             message = "Please provide a valid email format (e.g., user@example.com)")
    private String email;
    
    @Size(min = 8, max = 100, message = "Password must be between 8 and 100 characters")
    @Pattern(regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$", 
             message = "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character")
    private String password;
    
    @Pattern(regexp = "^\\d{6}$", message = "OTP must be exactly 6 digits")
    private String otp;
    
    private String role = "ROLE_CUSTOMER";
}
```

#### SignupRequest.java
```java
@Data
@NoArgsConstructor
public class SignupRequest {
    
    @NotBlank(message = "Full name is required")
    @Size(min = 2, max = 50, message = "Full name must be between 2 and 50 characters")
    @Pattern(regexp = "^[a-zA-Z\\s]+$", message = "Full name can only contain letters and spaces")
    private String fullName;
    
    @NotBlank(message = "Email is required")
    @Email(message = "Please provide a valid email address")
    @Pattern(regexp = "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$", 
             message = "Please provide a valid email format (e.g., user@example.com)")
    private String email;
    
    @Size(min = 8, max = 100, message = "Password must be between 8 and 100 characters")
    @Pattern(regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$", 
             message = "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character")
    private String password;
    
    private String confirmPassword;
    
    @Pattern(regexp = "^\\d{6}$", message = "OTP must be exactly 6 digits")
    private String otp;
    
    private String role = "ROLE_CUSTOMER";
}
```

### Service Layer Validation

#### AuthServiceImpl.java

Enhanced validation in the service layer:

```java
@Override
public String createUser(SignupRequest req) throws SellerException {
    String email = req.getEmail();
    String fullName = req.getFullName();
    String password = req.getPassword();
    String confirmPassword = req.getConfirmPassword();
    String role = req.getRole();
    String otp = req.getOtp();

    // Validate email
    if (!ValidationUtil.isValidEmail(email)) {
        throw new SellerException(ValidationUtil.getEmailRequirements());
    }

    // Validate full name
    if (!ValidationUtil.isValidName(fullName)) {
        throw new SellerException(ValidationUtil.getNameRequirements());
    }

    // Handle password-based registration
    if (password != null && !password.isEmpty()) {
        if (!ValidationUtil.isValidPassword(password)) {
            throw new SellerException(ValidationUtil.getPasswordRequirements());
        }
        if (!password.equals(confirmPassword)) {
            throw new SellerException("Passwords do not match");
        }
    }

    // Handle OTP-based registration
    if (otp != null && !otp.isEmpty()) {
        if (!ValidationUtil.isValidOtp(otp)) {
            throw new SellerException(ValidationUtil.getOtpRequirements());
        }
    }
}
```

## Validation Features

### Frontend Features:
1. **Real-time Validation**: Immediate feedback as users type
2. **Conditional Validation**: Different validation rules based on form state
3. **Clear Error Messages**: User-friendly error messages
4. **Disabled States**: Buttons disabled until validation passes
5. **Comprehensive Coverage**: Email, name, OTP, and password validation

### Backend Features:
1. **Request Validation**: Jakarta validation annotations
2. **Service Layer Validation**: Custom validation logic
3. **Comprehensive Error Handling**: Detailed error messages
4. **Security**: Input sanitization and validation
5. **Flexible Validation**: Support for both password and OTP-based authentication

## Error Messages

### Email Validation:
- "Email is required"
- "Please provide a valid email address"
- "Please provide a valid email format (e.g., user@example.com)"

### Password Validation:
- "Password must be between 8 and 100 characters"
- "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character"

### Name Validation:
- "Full name is required"
- "Full name must be between 2 and 50 characters"
- "Full name can only contain letters and spaces"

### OTP Validation:
- "OTP is required"
- "OTP must be exactly 6 digits"

## Usage Examples

### Frontend Usage:
```javascript
import { isValidEmail, isValidPassword, isValidOtp } from '../../../util/validation';

// Validate email
if (!isValidEmail(email)) {
    setError('Please enter a valid email address');
}

// Validate password
if (!isValidPassword(password)) {
    setError('Password must meet the requirements');
}

// Validate OTP
if (!isValidOtp(otp)) {
    setError('OTP must be exactly 6 digits');
}
```

### Backend Usage:
```java
// Validate email
if (!ValidationUtil.isValidEmail(email)) {
    throw new SellerException(ValidationUtil.getEmailRequirements());
}

// Validate password
if (!ValidationUtil.isValidPassword(password)) {
    throw new SellerException(ValidationUtil.getPasswordRequirements());
}

// Validate OTP
if (!ValidationUtil.isValidOtp(otp)) {
    throw new SellerException(ValidationUtil.getOtpRequirements());
}
```

## Testing

### Frontend Testing:
1. Test email validation with various formats
2. Test password validation with different strengths
3. Test OTP validation with different lengths
4. Test name validation with special characters
5. Test form submission with invalid data

### Backend Testing:
1. Test request validation with invalid data
2. Test service layer validation
3. Test error message generation
4. Test edge cases and boundary conditions

## Security Considerations

1. **Input Sanitization**: All inputs are trimmed and validated
2. **Regex Patterns**: Secure regex patterns that prevent injection attacks
3. **Error Messages**: Generic error messages to prevent information leakage
4. **Validation Layers**: Multiple validation layers for security
5. **Input Length Limits**: Reasonable limits to prevent DoS attacks

## Future Enhancements

1. **Password Strength Indicator**: Visual password strength meter
2. **Two-Factor Authentication**: Enhanced security with 2FA
3. **Rate Limiting**: Prevent brute force attacks
4. **CAPTCHA Integration**: Prevent automated attacks
5. **Audit Logging**: Track validation failures for security analysis
