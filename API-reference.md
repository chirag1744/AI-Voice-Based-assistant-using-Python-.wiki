Contents
1.	User Service
2.	Health Service
3.	ABHA Service	
4.	Notification Service



1.	User Service
{
    "openapi": "3.0.1",
    "info": {
        "title": "OpenAPI definition",
        "version": "v0"
    },
    "servers": [
        {
            "url": "https://api-staging.yatripulse.in/user-service",
            "description": "Generated server url"
        }
    ],
    "paths": {
        "/api/v1/yatri/verify-otp": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "verifyOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/OtpRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/OtpResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/validate/user-name-phone-number": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "validateUserNamePhoneNumber",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/ValidatePhoneNumberUserName"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/sign-up": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "signUp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/send-otp": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "sendOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/OtpRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/OtpResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/reset-password": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "resetPassword",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/PasswordResetResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/resend-otp": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "resendOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/OtpRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/OtpResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/login": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "login",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/LoginResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/forget-username": {
            "post": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "forgetUsername",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/ForgetUserName"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/password-encryption": {
            "post": {
                "tags": [
                    "password-encryption-controller"
                ],
                "operationId": "passwordEncryption",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/EncryptKeyRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "string"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/log/push-logs-last-hour": {
            "post": {
                "tags": [
                    "logs-config"
                ],
                "operationId": "ingestLogsInDb",
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/evaidya/sign-up": {
            "post": {
                "tags": [
                    "evaidya-yatri-pulse-user-controller"
                ],
                "operationId": "signUp_1",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/EvaidyaUserResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/caregiver/send-request/user-name/{user-name}": {
            "post": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "sendRequest",
                "parameters": [
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/caregiver/respond-request/request-status/{request-status}/user-name/{user-name}": {
            "post": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "respondRequest",
                "parameters": [
                    {
                        "name": "request-status",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string",
                            "enum": [
                                "ACCEPT",
                                "REJECT",
                                "ACCEPTED",
                                "REJECTED",
                                "PENDING"
                            ]
                        }
                    },
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/caregiver/get-token/user-name/{user-name}": {
            "post": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "getToken",
                "parameters": [
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/LoginResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/mobile-login-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "mobileLoginVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/mobile-login-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "mobileLoginOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/forget-abha-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "retriveAbhaIdVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/forget-abha-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "retriveAbhaIdOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-id/mobile-login-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaIdMobileLoginVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-id/mobile-login-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaIdMobileLoginOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-id/login-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaIdLoginVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-id/login-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaIdLoginOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-address/mobile-login-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaAddressMobileLoginOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-address/mobile-login-otp-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaAddressMobileOtpVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-address/login-otp": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaAddressLoginOtp",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/verification/abha-address/login-otp-verify": {
            "post": {
                "tags": [
                    "abha-verification-controller"
                ],
                "operationId": "abhaAddressOtpVerify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/save/abha-details": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "saveAbhaDetails",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaOTPVerificationResponse"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-qr": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "fetchAbhaQR",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-profile": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "fetchAbhaProfile",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GetABHAResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-details": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "fetchAbhaDetails",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/ABHAUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/ABHAProfile"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-card": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "fetchAbhaCard",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-card-pdf": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "fetchAbhaPdf",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/fetch/abha-address-suggestion": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "addressSuggestion",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/create/address": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "createAddress",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/auth-demo": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "createAbhaIdByDemo",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/aadhaar/verifyMobileOTP": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "verifyMobileOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/aadhaar/verifyAadhaarOTP": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "verifyOTP_1",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/aadhaar/generateMobileOTP": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "generateMobileOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha/registration/aadhaar/generateAadhaarOTP": {
            "post": {
                "tags": [
                    "abha-registration-controller"
                ],
                "operationId": "generateOTP",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/AbhaRegistrationRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/GeneralAbhaResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-detail": {
            "post": {
                "tags": [
                    "abha-detail-controller"
                ],
                "operationId": "getAbhaDb",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/ABHAUserDetails"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/update": {
            "patch": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "updateYatri",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/delete-medical-document": {
            "patch": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "deleteMedicalDocument",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/components/schemas/DocumentsPathRequest"
                                }
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/evaidya/update": {
            "patch": {
                "tags": [
                    "evaidya-yatri-pulse-user-controller"
                ],
                "operationId": "updateUser",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/YatriPulseUserRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/validate-user/{user-name}": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "validateUser",
                "parameters": [
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/phone-number/linked/{phone-number}": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "phoneNumberLinked",
                "parameters": [
                    {
                        "name": "phone-number",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/PhoneNumberLinkedResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/phone-number/linked/users/{phone-number}": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "phoneNumberLinkedUsers",
                "parameters": [
                    {
                        "name": "phone-number",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/PhoneNumberLinkedResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/get-user": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "getYatriPulseUser",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/YatriPulseUserResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/fetch/medical-reports": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "getMedicalReports",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/MedicalsReportsResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/fetch/document-type": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "documentType",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/DocumentTypeResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/yatri/fetch-vitals": {
            "get": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "fetchVitalsRecord",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/VitalsRecordResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/utility/pinCode/{pin_code}": {
            "get": {
                "tags": [
                    "utility-controller"
                ],
                "operationId": "getInfoByPinCode",
                "parameters": [
                    {
                        "name": "pin_code",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/PinCodeResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/tourism/getUserInfoByIDTP/{id}": {
            "get": {
                "tags": [
                    "tourism-portal-controller"
                ],
                "operationId": "getUserByIDTP",
                "parameters": [
                    {
                        "name": "id",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    },
                    {
                        "name": "consent",
                        "in": "query",
                        "required": false,
                        "schema": {
                            "type": "boolean",
                            "default": false
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/TourismUserDetails"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/log/remove/{date-time}": {
            "get": {
                "tags": [
                    "logs-config"
                ],
                "operationId": "removeKeyLogs",
                "parameters": [
                    {
                        "name": "date-time",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/log/date-time/{date-time}": {
            "get": {
                "tags": [
                    "logs-config"
                ],
                "operationId": "viewLogsManualy",
                "parameters": [
                    {
                        "name": "date-time",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "type": "object"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/evaidya/get-user/{user-name}/phoneNumber/{phone-number}": {
            "get": {
                "tags": [
                    "evaidya-yatri-pulse-user-controller"
                ],
                "operationId": "getYatriPulseUser_1",
                "parameters": [
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    },
                    {
                        "name": "phone-number",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/UserDetailsResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/caregiver/requests": {
            "get": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "viewCareGiverRequests",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/CareGiverCareRecipientResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/caregiver/phone-number/linked/users/{phone-number}": {
            "get": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "phoneNumberLinkedUsers_1",
                "parameters": [
                    {
                        "name": "phone-number",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/CareGiverCareRecipientResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/caregiver/care-giver-recipient": {
            "get": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "viewCareGiverRecipient",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/CareGiverCareRecipientResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/delete/user-metadata": {
            "delete": {
                "tags": [
                    "delete-user-meta-data-controller"
                ],
                "operationId": "deleteUserMetaData",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/DeleteUserMetaDataRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/yatri/delete/{id}": {
            "delete": {
                "tags": [
                    "yatri-pulse-user-controller"
                ],
                "operationId": "deleteYatri",
                "parameters": [
                    {
                        "name": "id",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/caregiver/remove-recipient/user-name/{user-name}": {
            "delete": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "removeRecipient",
                "parameters": [
                    {
                        "name": "user-name",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/caregiver/remove-caregiver": {
            "delete": {
                "tags": [
                    "care-giver-care-recipient-controller"
                ],
                "operationId": "removeCareGiver",
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        }
    },
    "components": {
        "schemas": {
            "OtpRequest": {
                "required": [
                    "phoneNumber",
                    "userName"
                ],
                "type": "object",
                "properties": {
                    "phoneNumber": {
                        "pattern": "(^$|[0-9]{10})",
                        "type": "string"
                    },
                    "otp": {
                        "type": "string"
                    },
                    "userName": {
                        "pattern": "^[a-zA-Z0-9]{5,20}$",
                        "type": "string"
                    },
                    "templateKey": {
                        "type": "string"
                    }
                }
            },
            "OtpResponse": {
                "type": "object",
                "properties": {
                    "message": {
                        "type": "string"
                    },
                    "attemptLeft": {
                        "type": "integer",
                        "format": "int64"
                    },
                    "rateLimitExceed": {
                        "type": "boolean"
                    }
                }
            },
            "ValidatePhoneNumberUserName": {
                "required": [
                    "phoneNumber",
                    "userName"
                ],
                "type": "object",
                "properties": {
                    "phoneNumber": {
                        "pattern": "(^$|[0-9]{10})",
                        "type": "string"
                    },
                    "userName": {
                        "pattern": "^[a-zA-Z0-9]{5,20}$",
                        "type": "string"
                    }
                }
            },
            "ABHAProfile": {
                "type": "object",
                "properties": {
                    "firstName": {
                        "type": "string"
                    },
                    "middleName": {
                        "type": "string"
                    },
                    "lastName": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "dob": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "photo": {
                        "type": "string"
                    },
                    "mobile": {
                        "type": "string"
                    },
                    "email": {
                        "type": "string"
                    },
                    "phrAddress": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "address": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "abhaType": {
                        "type": "string"
                    },
                    "abhaStatus": {
                        "type": "string"
                    },
                    "ABHANumber": {
                        "type": "string"
                    }
                }
            },
            "ActorEntity": {
                "type": "object",
                "properties": {
                    "auditUserName": {
                        "type": "string"
                    },
                    "auditPhoneNumber": {
                        "type": "string"
                    },
                    "auditOrganization": {
                        "type": "string"
                    }
                }
            },
            "DocumentsPath": {
                "type": "object",
                "properties": {
                    "createdOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "createdBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "lastModifiedBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    },
                    "yatriPulseUserId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "medicalDocumentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord"
                        ]
                    },
                    "hospitalLabName": {
                        "type": "string"
                    },
                    "visitPurpose": {
                        "type": "string"
                    },
                    "careContextId": {
                        "type": "string"
                    }
                }
            },
            "DocumentsPathRequest": {
                "type": "object",
                "properties": {
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    }
                }
            },
            "MedicalsReportsRequest": {
                "type": "object",
                "properties": {
                    "heartDisease": {
                        "type": "boolean"
                    },
                    "hypertension": {
                        "type": "boolean"
                    },
                    "respiratoryDiseaseOrAsthma": {
                        "type": "boolean"
                    },
                    "diabetesMellitus": {
                        "type": "boolean"
                    },
                    "tuberculosis": {
                        "type": "boolean"
                    },
                    "epilepsyOrAnyNeurologicalDisorder": {
                        "type": "boolean"
                    },
                    "kidneyOrUrinaryDisorder": {
                        "type": "boolean"
                    },
                    "cancer": {
                        "type": "boolean"
                    },
                    "migraineOrPersistentHeadache": {
                        "type": "boolean"
                    },
                    "anyAllergies": {
                        "type": "boolean"
                    },
                    "disorderOfTheJointsOrMusclesArthritisGout": {
                        "type": "boolean"
                    },
                    "anyMajorSurgery": {
                        "type": "boolean"
                    },
                    "noneOfTheAbove": {
                        "type": "boolean"
                    }
                }
            },
            "VitalsRecordRequest": {
                "type": "object",
                "properties": {
                    "systolicBp": {
                        "type": "string"
                    },
                    "diastolicBp": {
                        "type": "string"
                    },
                    "meanBp": {
                        "type": "string"
                    },
                    "heartRate": {
                        "type": "string"
                    },
                    "spo2": {
                        "type": "string"
                    },
                    "temperature": {
                        "type": "string"
                    },
                    "temperatureUnits": {
                        "type": "string"
                    },
                    "temperatureSource": {
                        "type": "string"
                    },
                    "ecg": {
                        "type": "string"
                    },
                    "height": {
                        "type": "string"
                    },
                    "heightUnits": {
                        "type": "string"
                    },
                    "weight": {
                        "type": "string"
                    },
                    "weightUnits": {
                        "type": "string"
                    },
                    "bloodSugar": {
                        "type": "string"
                    },
                    "location": {
                        "type": "string"
                    },
                    "age": {
                        "type": "string"
                    },
                    "bmi": {
                        "type": "string"
                    }
                }
            },
            "YatriDetailsRequest": {
                "type": "object",
                "properties": {
                    "fullName": {
                        "type": "string"
                    },
                    "emailId": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string",
                        "enum": [
                            "Male",
                            "Female",
                            "Other"
                        ]
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "tourStartDate": {
                        "type": "string"
                    },
                    "tourEndDate": {
                        "type": "string"
                    },
                    "tourDuration": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "createdByTime": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedByTime": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "age": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "address": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "state": {
                        "type": "string"
                    },
                    "district": {
                        "type": "string"
                    }
                }
            },
            "YatriPulseUserRequest": {
                "required": [
                    "phoneNumber"
                ],
                "type": "object",
                "properties": {
                    "userName": {
                        "pattern": "^[a-zA-Z0-9]{5,20}$",
                        "type": "string"
                    },
                    "password": {
                        "type": "string"
                    },
                    "sessionId": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "pattern": "(^$|[0-9]{10})",
                        "type": "string"
                    },
                    "otp": {
                        "type": "string"
                    },
                    "licenseAgreement": {
                        "type": "boolean"
                    },
                    "licenseAgreementTime": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "abhaNumber": {
                        "type": "string"
                    },
                    "documentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord"
                        ]
                    },
                    "hospitalLabName": {
                        "type": "string"
                    },
                    "visitPurpose": {
                        "type": "string"
                    },
                    "documentsPath": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/DocumentsPathRequest"
                        }
                    },
                    "governmentIdType": {
                        "type": "string",
                        "enum": [
                            "VOTER_ID_CARD",
                            "PASSPORT",
                            "PAN_CARD",
                            "DRIVING_LICENSE"
                        ]
                    },
                    "governmentId": {
                        "type": "string"
                    },
                    "idtpId": {
                        "type": "string"
                    },
                    "idypId": {
                        "type": "string"
                    },
                    "yatriDetails": {
                        "$ref": "#/components/schemas/YatriDetailsRequest"
                    },
                    "medicalsReports": {
                        "$ref": "#/components/schemas/MedicalsReportsRequest"
                    },
                    "templateKey": {
                        "type": "string"
                    },
                    "evaidyaUserId": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "dob": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string",
                        "enum": [
                            "HIGH_RISK",
                            "HIGH_RISK_FIT_TO_TRAVEL",
                            "HIGH_RISK_NOT_FIT_TO_TRAVEL",
                            "LOW_RISK",
                            "MEDIUM_RISK"
                        ]
                    },
                    "abhaProfile": {
                        "$ref": "#/components/schemas/ABHAProfile"
                    },
                    "vitalsRecord": {
                        "$ref": "#/components/schemas/VitalsRecordRequest"
                    },
                    "careContextId": {
                        "type": "string"
                    },
                    "documentsPathEntity": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/DocumentsPath"
                        }
                    }
                }
            },
            "PasswordResetResponse": {
                "type": "object",
                "properties": {
                    "message": {
                        "type": "string"
                    }
                }
            },
            "LoginResponse": {
                "type": "object",
                "properties": {
                    "token": {
                        "type": "string"
                    },
                    "yatri": {
                        "$ref": "#/components/schemas/YatriPulseUserRequest"
                    },
                    "message": {
                        "type": "string"
                    }
                }
            },
            "ForgetUserName": {
                "required": [
                    "phoneNumber"
                ],
                "type": "object",
                "properties": {
                    "phoneNumber": {
                        "pattern": "(^$|[0-9]{10})",
                        "type": "string"
                    },
                    "abhaNumber": {
                        "type": "string"
                    },
                    "governmentIdType": {
                        "type": "string",
                        "enum": [
                            "VOTER_ID_CARD",
                            "PASSPORT",
                            "PAN_CARD",
                            "DRIVING_LICENSE"
                        ]
                    },
                    "governmentId": {
                        "type": "string"
                    },
                    "otp": {
                        "type": "string"
                    }
                }
            },
            "EncryptKeyRequest": {
                "type": "object",
                "properties": {
                    "keyToEncrypt": {
                        "type": "string"
                    },
                    "publicKey": {
                        "type": "string"
                    },
                    "cipherType": {
                        "type": "string"
                    },
                    "privateKey": {
                        "type": "string"
                    }
                }
            },
            "EvaidyaUserResponse": {
                "type": "object",
                "properties": {
                    "userName": {
                        "type": "string"
                    },
                    "password": {
                        "type": "string"
                    }
                }
            },
            "AbhaRegistrationRequest": {
                "type": "object",
                "properties": {
                    "aadhaar": {
                        "type": "string"
                    },
                    "otp": {
                        "type": "string"
                    },
                    "txnId": {
                        "type": "string"
                    },
                    "mobile": {
                        "type": "string"
                    },
                    "consent": {
                        "type": "boolean"
                    },
                    "consentVersion": {
                        "type": "string"
                    },
                    "abhaAddress": {
                        "type": "string"
                    },
                    "preferred": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "authType": {
                        "type": "string"
                    },
                    "firstName": {
                        "type": "string"
                    },
                    "apiRouteSuffix": {
                        "type": "string"
                    },
                    "host": {
                        "type": "string"
                    },
                    "extenstion": {
                        "type": "string"
                    },
                    "aadharNumber": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "benefitName": {
                        "type": "string"
                    },
                    "mobileNumber": {
                        "type": "string"
                    },
                    "authMethod": {
                        "type": "string"
                    },
                    "healthid": {
                        "type": "string"
                    },
                    "templateKey": {
                        "type": "string"
                    },
                    "binded": {
                        "type": "boolean"
                    },
                    "abhaToken": {
                        "type": "string"
                    },
                    "ABHANumber": {
                        "type": "string"
                    }
                }
            },
            "GeneralAbhaResponse": {
                "type": "object",
                "properties": {
                    "txnId": {
                        "type": "string"
                    },
                    "message": {
                        "type": "string"
                    },
                    "mobile": {
                        "type": "string"
                    },
                    "tokens": {
                        "$ref": "#/components/schemas/Tokens"
                    },
                    "firstName": {
                        "type": "string"
                    },
                    "authType": {
                        "type": "string"
                    },
                    "mobileNumberMatched": {
                        "type": "boolean"
                    },
                    "abhaAddressList": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "preferredAbhaAddress": {
                        "type": "string"
                    },
                    "healthIdNumber": {
                        "type": "string"
                    },
                    "preSignedUrl": {
                        "type": "string"
                    },
                    "new": {
                        "type": "boolean"
                    },
                    "ABHANumber": {
                        "type": "string"
                    }
                }
            },
            "Tokens": {
                "type": "object",
                "properties": {
                    "token": {
                        "type": "string"
                    },
                    "expiresIn": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "refreshToken": {
                        "type": "string"
                    },
                    "refreshExpiresIn": {
                        "type": "integer",
                        "format": "int32"
                    }
                }
            },
            "AbhaOTPVerificationResponse": {
                "type": "object",
                "properties": {
                    "message": {
                        "type": "string"
                    },
                    "txnId": {
                        "type": "string"
                    },
                    "tokens": {
                        "$ref": "#/components/schemas/Tokens"
                    },
                    "isNew": {
                        "type": "boolean"
                    },
                    "authResult": {
                        "type": "string"
                    },
                    "accounts": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/ABHAProfile"
                        }
                    },
                    "token": {
                        "type": "string"
                    },
                    "expiresIn": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "refreshToken": {
                        "type": "string"
                    },
                    "refreshExpiresIn": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "requestMobile": {
                        "type": "string"
                    },
                    "ABHAProfile": {
                        "$ref": "#/components/schemas/ABHAProfile"
                    }
                }
            },
            "GetABHAResponse": {
                "type": "object",
                "properties": {
                    "healthIdNumber": {
                        "type": "string"
                    },
                    "healthId": {
                        "type": "string"
                    },
                    "preferredAbhaAddress": {
                        "type": "string"
                    },
                    "mobile": {
                        "type": "string"
                    },
                    "firstName": {
                        "type": "string"
                    },
                    "middleName": {
                        "type": "string"
                    },
                    "lastName": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "yearOfBirth": {
                        "type": "string"
                    },
                    "dayOfBirth": {
                        "type": "string"
                    },
                    "monthOfBirth": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "email": {
                        "type": "string"
                    },
                    "profilePhoto": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "subDistrictCode": {
                        "type": "string"
                    },
                    "villageCode": {
                        "type": "string"
                    },
                    "townCode": {
                        "type": "string"
                    },
                    "wardCode": {
                        "type": "string"
                    },
                    "pincode": {
                        "type": "string"
                    },
                    "address": {
                        "type": "string"
                    },
                    "kycPhoto": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    },
                    "districtName": {
                        "type": "string"
                    },
                    "subdistrictName": {
                        "type": "string"
                    },
                    "villageName": {
                        "type": "string"
                    },
                    "townName": {
                        "type": "string"
                    },
                    "wardName": {
                        "type": "string"
                    },
                    "authMethods": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "tags": {
                        "type": "object"
                    },
                    "kycVerified": {
                        "type": "boolean"
                    },
                    "verificationStatus": {
                        "type": "string"
                    },
                    "verificationType": {
                        "type": "string"
                    },
                    "emailVerified": {
                        "type": "boolean"
                    },
                    "jwtResponse": {
                        "$ref": "#/components/schemas/Tokens"
                    },
                    "phrAddress": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "abhaType": {
                        "type": "string"
                    },
                    "abhaStatus": {
                        "type": "string"
                    },
                    "message": {
                        "type": "string"
                    },
                    "ABHANumber": {
                        "type": "string"
                    }
                }
            },
            "ABHAUserRequest": {
                "required": [
                    "phoneNumber",
                    "userName"
                ],
                "type": "object",
                "properties": {
                    "userName": {
                        "pattern": "^[a-zA-Z]+\\s[a-zA-Z]+$",
                        "type": "string"
                    },
                    "phoneNumber": {
                        "pattern": "(^$|[0-9]{10})",
                        "type": "string"
                    },
                    "abhaProfile": {
                        "$ref": "#/components/schemas/ABHAProfile"
                    }
                }
            },
            "ABHAUserDetails": {
                "type": "object",
                "properties": {
                    "createdOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "createdBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "lastModifiedBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "abhaNumber": {
                        "type": "string"
                    },
                    "firstName": {
                        "type": "string"
                    },
                    "middleName": {
                        "type": "string"
                    },
                    "lastName": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "imagePath": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "emailId": {
                        "type": "string"
                    },
                    "phrAddress": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "address": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "districtName": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "abhaType": {
                        "type": "string"
                    },
                    "abhaStatus": {
                        "type": "string"
                    },
                    "yatriPulseUserId": {
                        "type": "string",
                        "format": "uuid"
                    }
                }
            },
            "PhoneNumberLinkedResponse": {
                "type": "object",
                "properties": {
                    "linkedWith": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "users": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "mobileNumber": {
                        "type": "string"
                    }
                }
            },
            "ABHAUserResponse": {
                "type": "object",
                "properties": {
                    "firstName": {
                        "type": "string"
                    },
                    "middleName": {
                        "type": "string"
                    },
                    "lastName": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "emailId": {
                        "type": "string"
                    },
                    "phrAddress": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "address": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "districtName": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "abhaType": {
                        "type": "string"
                    },
                    "abhaStatus": {
                        "type": "string"
                    },
                    "ABHANumber": {
                        "type": "string"
                    }
                }
            },
            "DocumentsPathResponse": {
                "type": "object",
                "properties": {
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    },
                    "createdOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "medicalDocumentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord"
                        ]
                    },
                    "hospitalLabName": {
                        "type": "string"
                    },
                    "visitPurpose": {
                        "type": "string"
                    }
                }
            },
            "MedicalsReportsResponse": {
                "type": "object",
                "properties": {
                    "heartDisease": {
                        "type": "boolean"
                    },
                    "hypertension": {
                        "type": "boolean"
                    },
                    "respiratoryDiseaseOrAsthma": {
                        "type": "boolean"
                    },
                    "diabetesMellitus": {
                        "type": "boolean"
                    },
                    "tuberculosis": {
                        "type": "boolean"
                    },
                    "epilepsyOrAnyNeurologicalDisorder": {
                        "type": "boolean"
                    },
                    "kidneyOrUrinaryDisorder": {
                        "type": "boolean"
                    },
                    "cancer": {
                        "type": "boolean"
                    },
                    "migraineOrPersistentHeadache": {
                        "type": "boolean"
                    },
                    "anyAllergies": {
                        "type": "boolean"
                    },
                    "disorderOfTheJointsOrMusclesArthritisGout": {
                        "type": "boolean"
                    },
                    "anyMajorSurgery": {
                        "type": "boolean"
                    },
                    "noneOfTheAbove": {
                        "type": "boolean"
                    }
                }
            },
            "TourismUserDetails": {
                "type": "object",
                "properties": {
                    "idtpId": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string",
                        "enum": [
                            "Male",
                            "Female",
                            "Other"
                        ]
                    },
                    "age": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "attemptLeft": {
                        "type": "string"
                    },
                    "address": {
                        "type": "string"
                    }
                }
            },
            "YatriDetailsResponse": {
                "type": "object",
                "properties": {
                    "fullName": {
                        "type": "string"
                    },
                    "emailId": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string",
                        "enum": [
                            "Male",
                            "Female",
                            "Other"
                        ]
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "tourStartDate": {
                        "type": "string"
                    },
                    "tourEndDate": {
                        "type": "string"
                    },
                    "tourDuration": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "age": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "address": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "state": {
                        "type": "string"
                    },
                    "district": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    }
                }
            },
            "YatriPulseUserResponse": {
                "type": "object",
                "properties": {
                    "userName": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "abhaUserId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "governmentIdType": {
                        "type": "string",
                        "enum": [
                            "VOTER_ID_CARD",
                            "PASSPORT",
                            "PAN_CARD",
                            "DRIVING_LICENSE"
                        ]
                    },
                    "governmentId": {
                        "type": "string"
                    },
                    "documentsPath": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/DocumentsPathResponse"
                        }
                    },
                    "yatriDetails": {
                        "$ref": "#/components/schemas/YatriDetailsResponse"
                    },
                    "medicalsReports": {
                        "$ref": "#/components/schemas/MedicalsReportsResponse"
                    },
                    "tourismUserInfo": {
                        "$ref": "#/components/schemas/TourismUserDetails"
                    },
                    "abhaUserDetails": {
                        "$ref": "#/components/schemas/ABHAUserResponse"
                    }
                }
            },
            "DocumentTypeResponse": {
                "type": "object",
                "properties": {
                    "documentType": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "enum": [
                                "VOTER_ID_CARD",
                                "PASSPORT",
                                "PAN_CARD",
                                "DRIVING_LICENSE"
                            ]
                        }
                    }
                }
            },
            "VitalsRecordResponse": {
                "type": "object",
                "properties": {
                    "systolicBp": {
                        "type": "string"
                    },
                    "diastolicBp": {
                        "type": "string"
                    },
                    "meanBp": {
                        "type": "string"
                    },
                    "heartRate": {
                        "type": "string"
                    },
                    "spo2": {
                        "type": "string"
                    },
                    "temperature": {
                        "type": "string"
                    },
                    "temperatureUnits": {
                        "type": "string"
                    },
                    "temperatureSource": {
                        "type": "string"
                    },
                    "ecg": {
                        "type": "string"
                    },
                    "height": {
                        "type": "string"
                    },
                    "heightUnits": {
                        "type": "string"
                    },
                    "weight": {
                        "type": "string"
                    },
                    "weightUnits": {
                        "type": "string"
                    },
                    "bloodSugar": {
                        "type": "string"
                    },
                    "location": {
                        "type": "string"
                    },
                    "bmi": {
                        "type": "string"
                    },
                    "age": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string",
                        "enum": [
                            "HIGH_RISK",
                            "HIGH_RISK_FIT_TO_TRAVEL",
                            "HIGH_RISK_NOT_FIT_TO_TRAVEL",
                            "LOW_RISK",
                            "MEDIUM_RISK"
                        ]
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "bloodPressureFullValue": {
                        "type": "string"
                    }
                }
            },
            "PinCodeResponse": {
                "type": "object",
                "properties": {
                    "district": {
                        "type": "string"
                    },
                    "state": {
                        "type": "string"
                    },
                    "city": {
                        "type": "string"
                    }
                }
            },
            "UserDetailsResponse": {
                "type": "object",
                "properties": {
                    "username": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "email": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "string"
                    },
                    "address": {
                        "type": "string"
                    },
                    "district": {
                        "type": "string"
                    },
                    "state": {
                        "type": "string"
                    },
                    "pinCode": {
                        "type": "string"
                    },
                    "tourStartDate": {
                        "type": "string"
                    },
                    "tourEndDate": {
                        "type": "string"
                    },
                    "tourDuration": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "abhaNumber": {
                        "type": "string"
                    },
                    "abhaAddress": {
                        "type": "string"
                    },
                    "medicalsReports": {
                        "$ref": "#/components/schemas/MedicalsReportsResponse"
                    }
                }
            },
            "CareGiverCareRecipientResponse": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "userName": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "requestStatus": {
                        "type": "string",
                        "enum": [
                            "ACCEPT",
                            "REJECT",
                            "ACCEPTED",
                            "REJECTED",
                            "PENDING"
                        ]
                    },
                    "careGiverRequests": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/CareGiverCareRecipientResponse"
                        }
                    },
                    "careGiverRecipient": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/UserBasicDetailsResp"
                        }
                    },
                    "careGiver": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/UserBasicDetailsResp"
                        }
                    }
                }
            },
            "UserBasicDetailsResp": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "userName": {
                        "type": "string"
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "fullName": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string",
                        "enum": [
                            "HIGH_RISK",
                            "HIGH_RISK_FIT_TO_TRAVEL",
                            "HIGH_RISK_NOT_FIT_TO_TRAVEL",
                            "LOW_RISK",
                            "MEDIUM_RISK"
                        ]
                    }
                }
            },
            "DeleteUserMetaDataRequest": {
                "type": "object",
                "properties": {
                    "abhaDetails": {
                        "type": "boolean"
                    },
                    "yatriDetails": {
                        "type": "boolean"
                    },
                    "tourismDetails": {
                        "type": "boolean"
                    }
                }
            }
        }
    }

2.	Health Service

{
    "openapi": "3.0.1",
    "info": {
        "title": "OpenAPI definition",
        "version": "v0"
    },
    "servers": [
        {
            "url": "https://api-staging.yatripulse.in/health-service",
            "description": "Generated server url"
        }
    ],
    "paths": {
        "/api/v1/medical/generate-upload-file-presigned-url": {
            "put": {
                "tags": [
                    "medical-certificate-controller"
                ],
                "operationId": "generateUploadFilePresignedUrl",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/components/schemas/DocumentsPathRequest"
                                }
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/DocumentsPathResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/state/get-code": {
            "post": {
                "tags": [
                    "state-controller"
                ],
                "operationId": "getStateId",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/StateRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/State"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/medical/save-medical-report": {
            "post": {
                "tags": [
                    "medical-certificate-controller"
                ],
                "operationId": "saveMedicalTemplate",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/MedicalsReportsRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        },
        "/api/v1/medical/generate-get-file-presigned-url": {
            "post": {
                "tags": [
                    "medical-certificate-controller"
                ],
                "operationId": "generateGetFilePresignedUrl",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/components/schemas/DocumentsPathRequest"
                                }
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/DocumentsPathResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/healthFacility/internal/save": {
            "post": {
                "tags": [
                    "health-facility-controller"
                ],
                "operationId": "saveHealthDetails",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/HealthFacility"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/HealthFacility"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/district/get-code": {
            "post": {
                "tags": [
                    "district-controller"
                ],
                "operationId": "getDistrict",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/DistrictRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/DistrictResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/state/internal/save": {
            "get": {
                "tags": [
                    "state-controller"
                ],
                "operationId": "saveState",
                "parameters": [
                    {
                        "name": "arg0",
                        "in": "query",
                        "required": true,
                        "schema": {
                            "$ref": "#/components/schemas/StateRequest"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/StateResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/state/all": {
            "get": {
                "tags": [
                    "state-controller"
                ],
                "operationId": "getState",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/StateResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/medical/fetch-medical-report": {
            "get": {
                "tags": [
                    "medical-certificate-controller"
                ],
                "operationId": "getMedicalReport",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/MedicalsReportsResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/healthFacility/all/state/{stateCode}/district/{districtCode}": {
            "get": {
                "tags": [
                    "health-facility-controller"
                ],
                "operationId": "getHealthDetails",
                "parameters": [
                    {
                        "name": "stateCode",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    },
                    {
                        "name": "districtCode",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/HealthFacilityResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/district/internal/save": {
            "get": {
                "tags": [
                    "district-controller"
                ],
                "operationId": "saveDistrict",
                "parameters": [
                    {
                        "name": "arg0",
                        "in": "query",
                        "required": true,
                        "schema": {
                            "$ref": "#/components/schemas/DistrictRequest"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/DistrictResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/district/all/state/{stateCode}": {
            "get": {
                "tags": [
                    "district-controller"
                ],
                "operationId": "getDistrict_1",
                "parameters": [
                    {
                        "name": "stateCode",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/DistrictResponse"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/medical/delete-medical-document": {
            "delete": {
                "tags": [
                    "medical-certificate-controller"
                ],
                "operationId": "deleteMedicalDocument",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "type": "array",
                                "items": {
                                    "$ref": "#/components/schemas/DocumentsPathRequest"
                                }
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK"
                    }
                }
            }
        }
    },
    "components": {
        "schemas": {
            "DocumentsPathRequest": {
                "type": "object",
                "properties": {
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    },
                    "fileBase64": {
                        "type": "string"
                    }
                }
            },
            "DocumentsPathResponse": {
                "type": "object",
                "properties": {
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    },
                    "presignedUrl": {
                        "type": "string"
                    }
                }
            },
            "StateRequest": {
                "required": [
                    "stateCode",
                    "stateName"
                ],
                "type": "object",
                "properties": {
                    "stateCode": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    },
                    "countryCode": {
                        "type": "string"
                    },
                    "countryName": {
                        "type": "string"
                    }
                }
            },
            "State": {
                "type": "object",
                "properties": {
                    "stateCode": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    },
                    "countryName": {
                        "type": "string"
                    },
                    "countryCode": {
                        "type": "string"
                    }
                }
            },
            "MedicalsReportsRequest": {
                "type": "object",
                "properties": {
                    "heartDisease": {
                        "type": "boolean"
                    },
                    "hypertension": {
                        "type": "boolean"
                    },
                    "respiratoryDiseaseOrAsthma": {
                        "type": "boolean"
                    },
                    "diabetesMellitus": {
                        "type": "boolean"
                    },
                    "tuberculosis": {
                        "type": "boolean"
                    },
                    "epilepsyOrAnyNeurologicalDisorder": {
                        "type": "boolean"
                    },
                    "kidneyOrUrinaryDisorder": {
                        "type": "boolean"
                    },
                    "cancer": {
                        "type": "boolean"
                    },
                    "migraineOrPersistentHeadache": {
                        "type": "boolean"
                    },
                    "anyAllergies": {
                        "type": "boolean"
                    },
                    "disorderOfTheJointsOrMusclesArthritisGout": {
                        "type": "boolean"
                    },
                    "anyMajorSurgery": {
                        "type": "boolean"
                    },
                    "noneOfTheAbove": {
                        "type": "boolean"
                    }
                }
            },
            "HealthFacility": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    },
                    "districtCode": {
                        "type": "string"
                    },
                    "facilityName": {
                        "type": "string"
                    },
                    "facilityId": {
                        "type": "string"
                    },
                    "facilityType": {
                        "type": "string"
                    },
                    "ownership": {
                        "type": "string"
                    },
                    "address": {
                        "type": "string"
                    },
                    "facilityStatus": {
                        "type": "string"
                    },
                    "abdmEnabled": {
                        "type": "boolean"
                    }
                }
            },
            "DistrictRequest": {
                "required": [
                    "districtCode",
                    "districtName",
                    "stateCode"
                ],
                "type": "object",
                "properties": {
                    "districtCode": {
                        "type": "string"
                    },
                    "districtName": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    }
                }
            },
            "DistrictResponse": {
                "type": "object",
                "properties": {
                    "districtCode": {
                        "type": "string"
                    },
                    "districtName": {
                        "type": "string"
                    },
                    "stateCode": {
                        "type": "string"
                    }
                }
            },
            "StateResponse": {
                "type": "object",
                "properties": {
                    "stateCode": {
                        "type": "string"
                    },
                    "stateName": {
                        "type": "string"
                    }
                }
            },
            "MedicalsReportsResponse": {
                "type": "object",
                "properties": {
                    "heartDisease": {
                        "type": "boolean"
                    },
                    "hypertension": {
                        "type": "boolean"
                    },
                    "respiratoryDiseaseOrAsthma": {
                        "type": "boolean"
                    },
                    "diabetesMellitus": {
                        "type": "boolean"
                    },
                    "tuberculosis": {
                        "type": "boolean"
                    },
                    "epilepsyOrAnyNeurologicalDisorder": {
                        "type": "boolean"
                    },
                    "kidneyOrUrinaryDisorder": {
                        "type": "boolean"
                    },
                    "cancer": {
                        "type": "boolean"
                    },
                    "migraineOrPersistentHeadache": {
                        "type": "boolean"
                    },
                    "anyAllergies": {
                        "type": "boolean"
                    },
                    "disorderOfTheJointsOrMusclesArthritisGout": {
                        "type": "boolean"
                    },
                    "anyMajorSurgery": {
                        "type": "boolean"
                    },
                    "noneOfTheAbove": {
                        "type": "boolean"
                    }
                }
            },
            "HealthFacilityResponse": {
                "type": "object",
                "properties": {
                    "facilityId": {
                        "type": "string"
                    },
                    "facilityName": {
                        "type": "string"
                    },
                    "facilityType": {
                        "type": "string"
                    },
                    "ownership": {
                        "type": "string"
                    },
                    "address": {
                        "type": "string"
                    }
                }
            }
        }
    }
}




3.	ABHA Service
{
    "openapi": "3.0.1",
    "info": {
        "title": "OpenAPI definition",
        "version": "v0"
    },
    "servers": [
        {
            "url": "https://api-staging.yatripulse.in/abha-service",
            "description": "Generated server url"
        }
    ],
    "paths": {
        "/v0.5/users/auth/on-init": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onInit",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPWebhookResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/users/auth/on-confirm": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onConfirm",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPWebhookResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/health-information/hip/request": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "requestHip",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPWebhookResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/consents/hiu/notify": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "hiuNotify",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/consents/hip/notify": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "notifyHip",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPWebhookResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/consent-requests/on-init": {
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "consentOnInit",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/encrypt": {
            "post": {
                "tags": [
                    "encryption-controller"
                ],
                "operationId": "encrypt",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/EncryptionRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/EncryptionResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/decrypt": {
            "post": {
                "tags": [
                    "decryption-controller"
                ],
                "operationId": "decrypt",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/DecryptionRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/DecryptionResponse"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/health-information/cm/request": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "requestDocument",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIURequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/fetch/consent-db": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "fetchConsentDB",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIURequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/Consent"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/fetch/consent-artefacts-db": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "fetchConsentArtefact",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIURequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/ConsentArtefact"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/data-push": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "dataPushDurl",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/ConsentArtefact"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/consents/fetch": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "fetchConsent",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIURequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/consent-requests/init": {
            "post": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "consentInit",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIURequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hip/link/add-contexts": {
            "post": {
                "tags": [
                    "hip-controller"
                ],
                "operationId": "addContext",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hip/auth/init": {
            "post": {
                "tags": [
                    "hip-controller"
                ],
                "operationId": "init",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hip/auth/confirm": {
            "post": {
                "tags": [
                    "hip-controller"
                ],
                "operationId": "confirm",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/HIPConfirmRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIPModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/generate-key-pair": {
            "get": {
                "tags": [
                    "key-pair-gen-controller"
                ],
                "operationId": "generate",
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/KeyMaterial"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/abha-hiu/get-fhir-bundle/hip/{hip-id}": {
            "get": {
                "tags": [
                    "hiu-controller"
                ],
                "operationId": "getFHIRBundle",
                "parameters": [
                    {
                        "name": "hip-id",
                        "in": "path",
                        "required": true,
                        "schema": {
                            "type": "string"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "type": "array",
                                    "items": {
                                        "$ref": "#/components/schemas/FhirBundle"
                                    }
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/health-information/hiu/on-request": {
            "get": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest",
                "parameters": [
                    {
                        "name": "arg0",
                        "in": "query",
                        "required": true,
                        "schema": {
                            "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "put": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_3",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_2",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "delete": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_5",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "options": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_6",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "head": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_1",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "patch": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onRequest_4",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/v0.5/consents/on-fetch": {
            "get": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch",
                "parameters": [
                    {
                        "name": "arg0",
                        "in": "query",
                        "required": true,
                        "schema": {
                            "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                        }
                    }
                ],
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "put": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_3",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "post": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_2",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "delete": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_5",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "options": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_6",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "head": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_1",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            },
            "patch": {
                "tags": [
                    "abha-webhook-controller"
                ],
                "operationId": "onFetch_4",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/BaseHIPWebhookRequest"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/BaseHIUModel"
                                }
                            }
                        }
                    }
                }
            }
        }
    },
    "components": {
        "schemas": {
            "ActorEntity": {
                "type": "object",
                "properties": {
                    "yatriUserName": {
                        "type": "string"
                    }
                }
            },
            "Address": {
                "type": "object",
                "properties": {
                    "line": {
                        "type": "string"
                    },
                    "district": {
                        "type": "string"
                    },
                    "state": {
                        "type": "string"
                    },
                    "pincode": {
                        "type": "object"
                    }
                }
            },
            "Auth": {
                "type": "object",
                "properties": {
                    "accessToken": {
                        "type": "string"
                    },
                    "patient": {
                        "$ref": "#/components/schemas/Patient"
                    },
                    "transactionId": {
                        "type": "string"
                    },
                    "mode": {
                        "type": "string"
                    },
                    "meta": {
                        "$ref": "#/components/schemas/Meta"
                    }
                }
            },
            "BaseHIPWebhookRequest": {
                "type": "object",
                "properties": {
                    "requestId": {
                        "type": "string"
                    },
                    "timestamp": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "auth": {
                        "$ref": "#/components/schemas/Auth"
                    },
                    "error": {
                        "type": "object"
                    },
                    "resp": {
                        "$ref": "#/components/schemas/Resp"
                    },
                    "transactionId": {
                        "type": "string"
                    },
                    "consentRequest": {
                        "$ref": "#/components/schemas/ConsentRequest"
                    },
                    "notification": {
                        "$ref": "#/components/schemas/HIUNotification"
                    },
                    "consent": {
                        "$ref": "#/components/schemas/ConsentFetchRequest"
                    },
                    "hiRequest": {
                        "$ref": "#/components/schemas/HiRequest"
                    },
                    "entries": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/HIUEntry"
                        }
                    },
                    "keyMaterial": {
                        "$ref": "#/components/schemas/KeyMaterial"
                    }
                }
            },
            "CareContextRequset": {
                "type": "object",
                "properties": {
                    "referenceNumber": {
                        "type": "string"
                    },
                    "display": {
                        "type": "string"
                    },
                    "patientReference": {
                        "type": "string"
                    },
                    "careContextReference": {
                        "type": "string"
                    }
                }
            },
            "Consent": {
                "type": "object",
                "properties": {
                    "createdOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "createdBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "lastModifiedBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "status": {
                        "type": "string",
                        "enum": [
                            "INITIATED",
                            "GRANTED",
                            "DENIED",
                            "REVOKED"
                        ]
                    },
                    "dateFrom": {
                        "type": "string"
                    },
                    "dateTo": {
                        "type": "string"
                    },
                    "dataEraseAt": {
                        "type": "string"
                    },
                    "hiTypes": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "enum": [
                                "OPConsultation",
                                "DiagnosticReport",
                                "DischargeSummary",
                                "Prescription",
                                "ImmunizationRecord",
                                "HealthDocumentRecord",
                                "WellnessRecord"
                            ]
                        }
                    },
                    "consentArtefacts": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/ConsentArtefact"
                        }
                    }
                }
            },
            "ConsentArtefact": {
                "type": "object",
                "properties": {
                    "createdOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "updatedOn": {
                        "type": "string",
                        "format": "date-time"
                    },
                    "createdBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "lastModifiedBy": {
                        "$ref": "#/components/schemas/ActorEntity"
                    },
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "abhaAddress": {
                        "type": "string"
                    },
                    "hipName": {
                        "type": "string"
                    },
                    "hipId": {
                        "type": "string"
                    },
                    "hiTypes": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "enum": [
                                "OPConsultation",
                                "DiagnosticReport",
                                "DischargeSummary",
                                "Prescription",
                                "ImmunizationRecord",
                                "HealthDocumentRecord",
                                "WellnessRecord"
                            ]
                        }
                    },
                    "accessMode": {
                        "type": "string"
                    },
                    "dateFrom": {
                        "type": "string"
                    },
                    "dateTo": {
                        "type": "string"
                    },
                    "dataEraseAt": {
                        "type": "string"
                    },
                    "patientIds": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "careContextIds": {
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "transactionRequestId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "transactionId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "consentId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "consent": {
                        "$ref": "#/components/schemas/Consent"
                    }
                }
            },
            "ConsentFetchRequest": {
                "type": "object",
                "properties": {
                    "status": {
                        "type": "string",
                        "enum": [
                            "INITIATED",
                            "GRANTED",
                            "DENIED",
                            "REVOKED"
                        ]
                    },
                    "consentDetail": {
                        "$ref": "#/components/schemas/ConsentRequest"
                    },
                    "signature": {
                        "type": "string"
                    }
                }
            },
            "ConsentRequest": {
                "type": "object",
                "properties": {
                    "purpose": {
                        "$ref": "#/components/schemas/HIUPurpose"
                    },
                    "patient": {
                        "$ref": "#/components/schemas/Patient"
                    },
                    "hiu": {
                        "$ref": "#/components/schemas/HiuRequest"
                    },
                    "requester": {
                        "$ref": "#/components/schemas/HIURequester"
                    },
                    "hiTypes": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "enum": [
                                "OPConsultation",
                                "DiagnosticReport",
                                "DischargeSummary",
                                "Prescription",
                                "ImmunizationRecord",
                                "HealthDocumentRecord",
                                "WellnessRecord"
                            ]
                        }
                    },
                    "permission": {
                        "$ref": "#/components/schemas/HIUPermission"
                    },
                    "schemaVersion": {
                        "type": "string"
                    },
                    "id": {
                        "type": "string"
                    },
                    "consentId": {
                        "type": "string"
                    },
                    "hip": {
                        "$ref": "#/components/schemas/HIPRequester"
                    },
                    "createdAt": {
                        "type": "string"
                    },
                    "lastUpdated": {
                        "type": "string"
                    },
                    "careContexts": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/CareContextRequset"
                        }
                    },
                    "consentManager": {
                        "$ref": "#/components/schemas/HIUConsentManager"
                    }
                }
            },
            "DateRange": {
                "type": "object",
                "properties": {
                    "from": {
                        "type": "string"
                    },
                    "to": {
                        "type": "string"
                    }
                }
            },
            "DhPublicKey": {
                "type": "object",
                "properties": {
                    "expiry": {
                        "type": "string"
                    },
                    "parameters": {
                        "type": "string"
                    },
                    "keyValue": {
                        "type": "string"
                    }
                }
            },
            "HIPRequester": {
                "type": "object",
                "properties": {
                    "type": {
                        "type": "string",
                        "enum": [
                            "HIP",
                            "HIU",
                            "HIMS",
                            "PHR",
                            "HRP",
                            "HIP_AND_HIU"
                        ]
                    },
                    "id": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    }
                }
            },
            "HIUConsentManager": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    }
                }
            },
            "HIUEntry": {
                "type": "object",
                "properties": {
                    "content": {
                        "type": "string"
                    },
                    "media": {
                        "type": "string"
                    },
                    "checksum": {
                        "type": "string"
                    },
                    "careContextReference": {
                        "type": "string"
                    }
                }
            },
            "HIUFrequency": {
                "type": "object",
                "properties": {
                    "unit": {
                        "type": "string"
                    },
                    "value": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "repeats": {
                        "type": "integer",
                        "format": "int32"
                    }
                }
            },
            "HIUNotification": {
                "type": "object",
                "properties": {
                    "consentRequestId": {
                        "type": "string"
                    },
                    "status": {
                        "type": "string"
                    },
                    "consentArtefacts": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/ConsentArtefact"
                        }
                    },
                    "consentDetail": {
                        "$ref": "#/components/schemas/ConsentRequest"
                    },
                    "consentId": {
                        "type": "string"
                    }
                }
            },
            "HIUPermission": {
                "type": "object",
                "properties": {
                    "accessMode": {
                        "type": "string"
                    },
                    "dateRange": {
                        "$ref": "#/components/schemas/DateRange"
                    },
                    "dataEraseAt": {
                        "type": "string"
                    },
                    "frequency": {
                        "$ref": "#/components/schemas/HIUFrequency"
                    }
                }
            },
            "HIUPurpose": {
                "type": "object",
                "properties": {
                    "text": {
                        "type": "string"
                    },
                    "code": {
                        "type": "string"
                    },
                    "refUri": {
                        "type": "string"
                    }
                }
            },
            "HIURequester": {
                "type": "object",
                "properties": {
                    "name": {
                        "type": "string"
                    },
                    "identifier": {
                        "$ref": "#/components/schemas/Identifier"
                    }
                }
            },
            "HiRequest": {
                "type": "object",
                "properties": {
                    "consent": {
                        "$ref": "#/components/schemas/ConsentRequest"
                    },
                    "dateRange": {
                        "$ref": "#/components/schemas/DateRange"
                    },
                    "dataPushUrl": {
                        "type": "string"
                    },
                    "keyMaterial": {
                        "$ref": "#/components/schemas/KeyMaterial"
                    },
                    "transactionId": {
                        "type": "string"
                    },
                    "sessionStatus": {
                        "type": "string"
                    }
                }
            },
            "HiuRequest": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    }
                }
            },
            "Identifier": {
                "type": "object",
                "properties": {
                    "type": {
                        "type": "string"
                    },
                    "value": {
                        "type": "string"
                    },
                    "system": {
                        "type": "string"
                    }
                }
            },
            "KeyMaterial": {
                "type": "object",
                "properties": {
                    "cryptoAlg": {
                        "type": "string"
                    },
                    "curve": {
                        "type": "string"
                    },
                    "dhPublicKey": {
                        "$ref": "#/components/schemas/DhPublicKey"
                    },
                    "nonce": {
                        "type": "string"
                    }
                }
            },
            "Meta": {
                "type": "object",
                "properties": {
                    "hint": {
                        "type": "string"
                    },
                    "expiry": {
                        "type": "string",
                        "format": "date-time"
                    }
                }
            },
            "Patient": {
                "type": "object",
                "properties": {
                    "referenceNumber": {
                        "type": "string"
                    },
                    "display": {
                        "type": "string"
                    },
                    "careContexts": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/CareContextRequset"
                        }
                    },
                    "id": {
                        "type": "string"
                    },
                    "name": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "yearOfBirth": {
                        "type": "integer",
                        "format": "int32"
                    },
                    "address": {
                        "$ref": "#/components/schemas/Address"
                    },
                    "identifiers": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/Identifier"
                        }
                    }
                }
            },
            "Resp": {
                "type": "object",
                "properties": {
                    "requestId": {
                        "type": "string"
                    }
                }
            },
            "BaseHIPWebhookResponse": {
                "type": "object"
            },
            "BaseHIUModel": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "message": {
                        "type": "string"
                    },
                    "consent": {
                        "$ref": "#/components/schemas/Consent"
                    }
                }
            },
            "EncryptionRequest": {
                "type": "object",
                "properties": {
                    "stringToEncrypt": {
                        "type": "string"
                    },
                    "senderNonce": {
                        "type": "string"
                    },
                    "requesterNonce": {
                        "type": "string"
                    },
                    "senderPrivateKey": {
                        "type": "string"
                    },
                    "requesterPublicKey": {
                        "type": "string"
                    }
                }
            },
            "EncryptionResponse": {
                "type": "object",
                "properties": {
                    "encryptedData": {
                        "type": "string"
                    }
                }
            },
            "DecryptionRequest": {
                "type": "object",
                "properties": {
                    "encryptedData": {
                        "type": "string"
                    },
                    "requesterNonce": {
                        "type": "string"
                    },
                    "senderNonce": {
                        "type": "string"
                    },
                    "requesterPrivateKey": {
                        "type": "string"
                    },
                    "senderPublicKey": {
                        "type": "string"
                    }
                }
            },
            "DecryptionResponse": {
                "type": "object",
                "properties": {
                    "decryptedData": {
                        "type": "string"
                    }
                }
            },
            "BaseHIURequest": {
                "type": "object",
                "properties": {
                    "requestId": {
                        "type": "string"
                    },
                    "timestamp": {
                        "type": "string"
                    },
                    "consent": {
                        "$ref": "#/components/schemas/ConsentRequest"
                    },
                    "consentId": {
                        "type": "string"
                    },
                    "hiRequest": {
                        "$ref": "#/components/schemas/HiRequest"
                    },
                    "dateRange": {
                        "$ref": "#/components/schemas/DateRange"
                    },
                    "dataEraseAt": {
                        "type": "string"
                    },
                    "consentIds": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "format": "uuid"
                        }
                    },
                    "hiTypes": {
                        "type": "array",
                        "items": {
                            "type": "string",
                            "enum": [
                                "OPConsultation",
                                "DiagnosticReport",
                                "DischargeSummary",
                                "Prescription",
                                "ImmunizationRecord",
                                "HealthDocumentRecord",
                                "WellnessRecord"
                            ]
                        }
                    },
                    "userName": {
                        "type": "string"
                    },
                    "onRequestKey": {
                        "type": "string",
                        "format": "uuid"
                    }
                }
            },
            "BaseHIPRequest": {
                "type": "object",
                "properties": {
                    "visitPurpose": {
                        "type": "string"
                    },
                    "documentsPathEntity": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/DocumentsPath"
                        }
                    },
                    "documentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord",
                            "WellnessRecord"
                        ]
                    },
                    "careContextId": {
                        "type": "string"
                    },
                    "requestId": {
                        "type": "string"
                    },
                    "timestamp": {
                        "type": "string"
                    },
                    "query": {
                        "$ref": "#/components/schemas/HIPQuery"
                    },
                    "transactionId": {
                        "type": "string"
                    },
                    "link": {
                        "$ref": "#/components/schemas/Link"
                    },
                    "patient": {
                        "$ref": "#/components/schemas/Patient"
                    }
                }
            },
            "DocumentsPath": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "fileName": {
                        "type": "string"
                    },
                    "filePath": {
                        "type": "string"
                    },
                    "yatriPulseUserId": {
                        "type": "string",
                        "format": "uuid"
                    },
                    "medicalDocumentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord",
                            "WellnessRecord"
                        ]
                    },
                    "hospitalLabName": {
                        "type": "string"
                    },
                    "visitPurpose": {
                        "type": "string"
                    },
                    "careContextId": {
                        "type": "string"
                    }
                }
            },
            "HIPQuery": {
                "type": "object",
                "properties": {
                    "id": {
                        "type": "string"
                    },
                    "purpose": {
                        "type": "string"
                    },
                    "authMode": {
                        "type": "string",
                        "enum": [
                            "DEMOGRAPHICS",
                            "MOBILE_OTP",
                            "AADHAAR_OTP"
                        ]
                    },
                    "requester": {
                        "$ref": "#/components/schemas/HIPRequester"
                    }
                }
            },
            "Link": {
                "type": "object",
                "properties": {
                    "accessToken": {
                        "type": "string"
                    },
                    "patient": {
                        "$ref": "#/components/schemas/Patient"
                    }
                }
            },
            "BaseHIPModel": {
                "type": "object",
                "properties": {
                    "message": {
                        "type": "string"
                    },
                    "code": {
                        "type": "string"
                    }
                }
            },
            "Credential": {
                "type": "object",
                "properties": {
                    "demographic": {
                        "$ref": "#/components/schemas/DemographicCredential"
                    },
                    "authCode": {
                        "type": "string"
                    }
                }
            },
            "DemographicCredential": {
                "type": "object",
                "properties": {
                    "name": {
                        "type": "string"
                    },
                    "gender": {
                        "type": "string"
                    },
                    "dateOfBirth": {
                        "type": "string"
                    }
                }
            },
            "HIPConfirmRequest": {
                "type": "object",
                "properties": {
                    "visitPurpose": {
                        "type": "string"
                    },
                    "documentsPathEntity": {
                        "type": "array",
                        "items": {
                            "$ref": "#/components/schemas/DocumentsPath"
                        }
                    },
                    "documentType": {
                        "type": "string",
                        "enum": [
                            "OPConsultation",
                            "DiagnosticReport",
                            "DischargeSummary",
                            "Prescription",
                            "ImmunizationRecord",
                            "HealthDocumentRecord",
                            "WellnessRecord"
                        ]
                    },
                    "careContextId": {
                        "type": "string"
                    },
                    "requestId": {
                        "type": "string"
                    },
                    "timestamp": {
                        "type": "string"
                    },
                    "query": {
                        "$ref": "#/components/schemas/HIPQuery"
                    },
                    "transactionId": {
                        "type": "string"
                    },
                    "link": {
                        "$ref": "#/components/schemas/Link"
                    },
                    "patient": {
                        "$ref": "#/components/schemas/Patient"
                    },
                    "credential": {
                        "$ref": "#/components/schemas/Credential"
                    }
                }
            },
            "FhirBundle": {
                "type": "object",
                "properties": {
                    "content": {
                        "type": "string"
                    }
                }
            }
        }
    }
}

4.	Notification Service
{
    "openapi": "3.0.1",
    "info": {
        "title": "OpenAPI definition",
        "version": "v0"
    },
    "servers": [
        {
            "url": "https://api-staging.yatripulse.in/notification-service",
            "description": "Generated server url"
        }
    ],
    "paths": {
        "/api/v1/sms/send-sms": {
            "post": {
                "tags": [
                    "sms-controller"
                ],
                "operationId": "sendSMS",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/NotificationRequestModel"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/NotificationStatus"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/sms/notify-number": {
            "post": {
                "tags": [
                    "sms-controller"
                ],
                "operationId": "notifyNumber",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/NotificationRequestModel"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/NotificationStatus"
                                }
                            }
                        }
                    }
                }
            }
        },
        "/api/v1/email/send-email": {
            "post": {
                "tags": [
                    "ses-mail-controller"
                ],
                "operationId": "sendEmailSES",
                "requestBody": {
                    "content": {
                        "application/json": {
                            "schema": {
                                "$ref": "#/components/schemas/NotificationRequestModel"
                            }
                        }
                    },
                    "required": true
                },
                "responses": {
                    "200": {
                        "description": "OK",
                        "content": {
                            "*/*": {
                                "schema": {
                                    "$ref": "#/components/schemas/NotificationStatus"
                                }
                            }
                        }
                    }
                }
            }
        }
    },
    "components": {
        "schemas": {
            "NotificationRequestModel": {
                "type": "object",
                "properties": {
                    "subject": {
                        "type": "string"
                    },
                    "emailFrom": {
                        "type": "string"
                    },
                    "emailTo": {
                        "uniqueItems": true,
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "copyTo": {
                        "uniqueItems": true,
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "attachFiles": {
                        "uniqueItems": true,
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "messageBody": {
                        "type": "string"
                    },
                    "bcc": {
                        "uniqueItems": true,
                        "type": "array",
                        "items": {
                            "type": "string"
                        }
                    },
                    "phoneNumber": {
                        "type": "string"
                    },
                    "currentToken": {
                        "type": "string"
                    },
                    "templateKey": {
                        "type": "string"
                    }
                }
            },
            "NotificationStatus": {
                "type": "object",
                "properties": {
                    "status": {
                        "type": "string",
                        "enum": [
                            "100 CONTINUE",
                            "101 SWITCHING_PROTOCOLS",
                            "102 PROCESSING",
                            "103 EARLY_HINTS",
                            "103 CHECKPOINT",
                            "200 OK",
                            "201 CREATED",
                            "202 ACCEPTED",
                            "203 NON_AUTHORITATIVE_INFORMATION",
                            "204 NO_CONTENT",
                            "205 RESET_CONTENT",
                            "206 PARTIAL_CONTENT",
                            "207 MULTI_STATUS",
                            "208 ALREADY_REPORTED",
                            "226 IM_USED",
                            "300 MULTIPLE_CHOICES",
                            "301 MOVED_PERMANENTLY",
                            "302 FOUND",
                            "302 MOVED_TEMPORARILY",
                            "303 SEE_OTHER",
                            "304 NOT_MODIFIED",
                            "305 USE_PROXY",
                            "307 TEMPORARY_REDIRECT",
                            "308 PERMANENT_REDIRECT",
                            "400 BAD_REQUEST",
                            "401 UNAUTHORIZED",
                            "402 PAYMENT_REQUIRED",
                            "403 FORBIDDEN",
                            "404 NOT_FOUND",
                            "405 METHOD_NOT_ALLOWED",
                            "406 NOT_ACCEPTABLE",
                            "407 PROXY_AUTHENTICATION_REQUIRED",
                            "408 REQUEST_TIMEOUT",
                            "409 CONFLICT",
                            "410 GONE",
                            "411 LENGTH_REQUIRED",
                            "412 PRECONDITION_FAILED",
                            "413 PAYLOAD_TOO_LARGE",
                            "413 REQUEST_ENTITY_TOO_LARGE",
                            "414 URI_TOO_LONG",
                            "414 REQUEST_URI_TOO_LONG",
                            "415 UNSUPPORTED_MEDIA_TYPE",
                            "416 REQUESTED_RANGE_NOT_SATISFIABLE",
                            "417 EXPECTATION_FAILED",
                            "418 I_AM_A_TEAPOT",
                            "419 INSUFFICIENT_SPACE_ON_RESOURCE",
                            "420 METHOD_FAILURE",
                            "421 DESTINATION_LOCKED",
                            "422 UNPROCESSABLE_ENTITY",
                            "423 LOCKED",
                            "424 FAILED_DEPENDENCY",
                            "425 TOO_EARLY",
                            "426 UPGRADE_REQUIRED",
                            "428 PRECONDITION_REQUIRED",
                            "429 TOO_MANY_REQUESTS",
                            "431 REQUEST_HEADER_FIELDS_TOO_LARGE",
                            "451 UNAVAILABLE_FOR_LEGAL_REASONS",
                            "500 INTERNAL_SERVER_ERROR",
                            "501 NOT_IMPLEMENTED",
                            "502 BAD_GATEWAY",
                            "503 SERVICE_UNAVAILABLE",
                            "504 GATEWAY_TIMEOUT",
                            "505 HTTP_VERSION_NOT_SUPPORTED",
                            "506 VARIANT_ALSO_NEGOTIATES",
                            "507 INSUFFICIENT_STORAGE",
                            "508 LOOP_DETECTED",
                            "509 BANDWIDTH_LIMIT_EXCEEDED",
                            "510 NOT_EXTENDED",
                            "511 NETWORK_AUTHENTICATION_REQUIRED"
                        ]
                    },
                    "message": {
                        "type": "string"
                    }
                }
            }
        }
    }
}
