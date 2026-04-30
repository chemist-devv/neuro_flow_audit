# NeuroFlow Frontend Gap Analysis Report

## Executive Summary

This report provides a comprehensive analysis of the current frontend implementation against the documented backend API requirements. The analysis reveals significant gaps in authentication flows, endpoint mappings, data models, and missing critical features like triage management and proper queue operations.

**Key Findings:**
- 🔴 **Critical**: Authentication endpoints are completely misaligned with backend
- 🔴 **Critical**: Missing triage system integration entirely
- 🔴 **Critical**: OPD queue endpoints don't match backend structure
- 🟡 **Medium**: Data models missing key fields and proper typing
- 🟡 **Medium**: Patient dashboard integration incomplete

---

## 1. Authentication System Gaps

### 🔴 Critical Issues

#### Patient Authentication Flow

**Current Frontend Implementation:**
```typescript
// patientAuthService.ts - INCORRECT ENDPOINTS
login: `${authHost}/auth/login`,           // ❌ WRONG
signup: `${authHost}/auth/register`,       // ❌ WRONG
```

**Required Backend Endpoints:**
```typescript
// From Frontend_Integration.md - CORRECT ENDPOINTS
POST /api/v1/auth/login                    // ✅ CORRECT
POST /api/v1/auth/register                  // ✅ CORRECT
POST /api/v1/auth/verify/email/{id}        // ✅ MISSING
POST /api/v1/auth/verify/sms/{id}          // ✅ MISSING
```

#### Missing Verification Flow

**Gap:** Frontend has no integration with the 2-step verification system
- ❌ No email OTP verification implementation
- ❌ No SMS OTP verification implementation  
- ❌ No verification status checking
- ❌ No resend OTP functionality

**Required Implementation:**
```typescript
// Missing methods to add to patientAuthService.ts
async verifyEmailOTP(verificationId: string, otp: string): Promise<AuthResponse>
async sendSMSOTP(verificationId: string): Promise<AuthResponse>
async verifySMSOTP(verificationId: string, otp: string): Promise<AuthResponse>
async resendOTP(verificationId: string, channel: string): Promise<AuthResponse>
async getVerificationStatus(verificationId: string): Promise<VerificationStatus>
```

#### Staff Authentication Missing

**Gap:** No staff authentication implementation
- ❌ No staff registration endpoint
- ❌ No staff login endpoint
- ❌ No staff approval workflow
- ❌ No role-based access control

**Required Implementation:**
```typescript
// Missing staffAuthService.ts
class StaffAuthService {
  async registerStaff(data: RegisterStaffDto): Promise<AuthResponse>
  async loginStaff(email: string, password: string): Promise<AuthResponse>
  async getCurrentUser(): Promise<User>
}
```

### 🟡 Data Model Issues

**Current Patient Type:**
```typescript
// types/patient.ts - INCOMPLETE
interface Patient {
  id: string;
  email: string;
  first_name: string;
  last_name: string;
  phone_number?: string;        // ❌ Should be required
  gender?: string;               // ❌ Should be required
  dob?: string;                  // ❌ Should be required
  preferred_contact?: string;    // ❌ Should be required
}
```

**Required Patient Type:**
```typescript
// types/patient.ts - CORRECTED
interface Patient {
  id: string;
  user_id?: string;
  first_name: string;
  last_name: string;
  gender: 'male' | 'female' | 'other';
  dob: string;                   // ✅ Required
  phone_number: string;          // ✅ Required  
  email: string;                 // ✅ Required
  preferred_contact?: 'email' | 'sms';
  created_at: string;
  updated_at?: string;
}
```

---

## 2. Appointment System Gaps

### 🔴 Critical Endpoint Mismatches

**Current Frontend API:**
```typescript
// data/api.ts - INCORRECT STRUCTURE
appointments: `${host}/api/appointments`,           // ❌ WRONG PATH
create: `${host}/api/appointments`,                 // ❌ MISSING /v1
cancel: `${host}/api/appointments/`,                // ❌ WRONG ENDPOINT
```

**Required Backend API:**
```typescript
// SHOULD BE:
appointments: `${authHost}/appointments`,           // ✅ CORRECT
create: `${authHost}/appointments`,                 // ✅ CORRECT
cancel: `${authHost}/appointments/{id}/cancel`,     // ✅ CORRECT ENDPOINT
```

### 🟡 Missing Appointment Features

**Missing Endpoints:**
- ❌ `GET /api/v1/appointments/mine` - List user's appointments
- ❌ `GET /api/v1/appointments/pending` - List pending appointments  
- ❌ `PATCH /api/v1/appointments/{id}` - Update appointment
- ❌ `GET /api/v1/appointments/{id}` - Get single appointment

### 🔴 Data Model Mismatches

**Current Appointment Type:**
```typescript
// types/patient.ts - MISSING CRITICAL FIELDS
interface Appointment {
  id: string;
  patient_id: string;
  medical_description: string | null;
  visiting_status: string;
  discharge_type: string | null;
  priority_rank: number | null;
  severity_score: number | null;
  status: string | null;
  created_at: string | null;
  updated_at: string | null;
  scheduled_time?: string | null;      // ❌ WRONG FIELD
}
```

**Required Appointment Type:**
```typescript
// types/patient.ts - CORRECTED
interface Appointment {
  id: string;
  patient_id: string;
  created_by_user_id: string;           // ✅ MISSING
  created_by_role: 'DOCTOR' | 'OPD_OPERATOR'; // ✅ MISSING
  medical_description?: string;
  visiting_status: string;
  discharge_type?: string;
  priority_rank?: number;
  severity_score?: number;
  status?: string;
  scheduled_date?: string;              // ✅ CORRECT FIELD NAME
  final_queue_position?: number;        // ✅ MISSING
  scheduled_start?: string;             // ✅ MISSING
  scheduled_end?: string;               // ✅ MISSING
  triage_recommendation?: TriageDecision; // ✅ MISSING
  final_decision?: TriageDecision;      // ✅ MISSING
  final_decision_source?: FinalDecisionSource; // ✅ MISSING
  created_at: string;
  updated_at: string;
  patient?: Patient;                    // ✅ MISSING RELATION
}
```

---

## 3. Triage System - COMPLETELY MISSING

### 🔴 Critical Gap: No Triage Integration

The frontend has **zero integration** with the triage system, which is a core backend feature.

**Missing Entire Triage Module:**
- ❌ No triage batch management
- ❌ No AI decision review interface  
- ❌ No queue position management
- ❌ No doctor override functionality
- ❌ No batch confirmation workflow

**Required Implementation:**
```typescript
// Missing triageService.ts
class TriageService {
  async runTriageBatch(): Promise<BatchResponse>
  async getOpenBatch(): Promise<TriageBatch>
  async getBatchItems(batchId: string, filters?: BatchFilters): Promise<BatchItemsResponse>
  async overrideDecision(batchId: string, appointmentId: string, decision: TriageDecision, reason?: string): Promise<OverrideResponse>
  async swapQueuePositions(batchId: string, firstId: string, secondId: string): Promise<SwapResponse>
  async insertAtPosition(batchId: string, appointmentId: string, position: number): Promise<InsertResponse>
  async confirmBatch(batchId: string): Promise<ConfirmResponse>
  async getFinalizedQueue(batchId?: string): Promise<QueueResponse>
  async getMyQueue(): Promise<PatientQueueResponse>
}
```

**Required Components:**
- ❌ `TriageDashboard` - Review AI recommendations
- ❌ `BatchReview` - Doctor decision interface  
- ❌ `QueueManager` - Position management
- ❌ `DecisionOverride` - Override reasons
- ❌ `BatchConfirmation` - Finalize batch

**Required Types:**
```typescript
// Missing types/triage.ts
interface TriageBatch {
  id: string;
  status: 'OPEN' | 'FINALIZED' | 'CANCELLED';
  scheduled_clinic_date: string;
  capacity_limit?: number;
  decision_window_start?: string;
  decision_window_end?: string;
  triggered_at?: string;
  finalized_at?: string;
  created_at: string;
}

interface TriageBatchItem {
  id: string;
  appointment_id: string;
  ai_priority_rank?: number;
  ai_severity_score?: number;
  ai_recommendation?: TriageDecision;
  doctor_final_decision?: TriageDecision;
  doctor_final_rank?: number;
  doctor_override_reason?: string;
  queue_position?: number;
  scheduled_start?: string;
  scheduled_end?: string;
  appointment: Appointment;
}

enum TriageDecision {
  APPROVE = 'APPROVE',
  REBOOK = 'REBOOK'
}
```

---

## 4. OPD Queue System Gaps

### 🔴 Critical Endpoint Mismatches

**Current Frontend API:**
```typescript
// data/api.ts - COMPLETELY WRONG STRUCTURE
queue: {
  getAll: `${host}/api/queue`,                    // ❌ WRONG
  update: (id: number) => `${host}/api/queue/${id}`, // ❌ WRONG
  complete: (id: number) => `${host}/api/queue/${id}/complete`, // ❌ WRONG
  markUnavailable: (id: number) => `${host}/api/queue/${id}/unavailable`, // ❌ WRONG
}
```

**Required Backend API:**
```typescript
// SHOULD BE:
queue: {
  today: `${authHost}/opd/queue/today`,          // ✅ CORRECT
  stats: `${authHost}/opd/queue/stats`,          // ✅ MISSING
  next: `${authHost}/opd/queue/next`,            // ✅ MISSING
  current: `${authHost}/opd/queue/current`,      // ✅ MISSING
  callNext: `${authHost}/opd/queue/call-next`,    // ✅ MISSING
  complete: (id: number) => `${authHost}/opd/queue/${id}/complete`, // ✅ CORRECT
  updateStatus: (id: number) => `${authHost}/opd/queue/${id}/status`, // ✅ MISSING
  markNoShow: (id: number) => `${authHost}/opd/queue/${id}/no-show`, // ✅ MISSING
  finalizeDay: `${authHost}/opd/queue/finalize-day` // ✅ MISSING
}
```

### 🔴 Missing Queue Features

**Missing Critical Operations:**
- ❌ Get today's queue with patient details
- ❌ Get queue statistics  
- ❌ Get next patient to serve
- ❌ Get current patient being served
- ❌ Call next patient functionality
- ❌ Mark no-show functionality
- ❌ Finalize day functionality

### 🟡 Data Model Issues

**Current QueueItem Type:**
```typescript
// types/opd.ts - MISSING CRITICAL FIELDS
interface QueueItem {
  id: number;
  appointment_id: string;
  patient_id: string;
  queue_position: number;
  status: 'approved' | 'in_progress' | 'completed' | 'unavailable';
  completed_time: string | null;
  created_at: string;
  updated_at: string;
  // ❌ MISSING: queue_label, scheduled_date, estimated_time, called_at, started_at, no_show_marked_at, served_by_user_id
}
```

**Required QueueItem Type:**
```typescript
// types/opd.ts - CORRECTED
interface QueueItem {
  id: number;
  appointment_id: string;
  patient_id: string;
  served_by_user_id?: string;
  queue_position: number;
  queue_label?: string;               // ✅ MISSING
  scheduled_date: string;             // ✅ MISSING
  estimated_time?: string;             // ✅ MISSING
  status: OpdQueueStatus;             // ✅ UPDATED ENUM
  called_at?: string;                 // ✅ MISSING
  started_at?: string;                // ✅ MISSING
  completed_time?: string;            // ✅ RENAMED
  no_show_marked_at?: string;         // ✅ MISSING
  created_at: string;
  updated_at: string;
  appointment: Appointment;           // ✅ MISSING RELATION
  patient: Patient;                   // ✅ MISSING RELATION
  served_by?: User;                   // ✅ MISSING RELATION
}

enum OpdQueueStatus {
  APPROVED = 'APPROVED',
  IN_PROGRESS = 'IN_PROGRESS', 
  COMPLETED = 'COMPLETED',
  UNAVAILABLE = 'UNAVAILABLE',
  NO_SHOW = 'NO_SHOW'                 // ✅ MISSING
}
```

---

## 5. Patient Dashboard Gaps

### 🟡 Incomplete Dashboard Integration

**Current Implementation:**
- ❌ No dashboard summary endpoint integration
- ❌ No current queue status display
- ❌ No latest appointment information
- ❌ No upcoming appointments list

**Required Implementation:**
```typescript
// Missing patientDashboardService.ts
class PatientDashboardService {
  async getDashboardSummary(): Promise<DashboardSummary>
}

interface DashboardSummary {
  latest_appointment?: Appointment;
  current_queue?: {
    queue_position: number;
    queue_label: string;
    scheduled_start: string;
    scheduled_end: string;
    status: OpdQueueStatus;
  };
  upcoming_appointments: Appointment[];
}
```

**Required Endpoint:**
```typescript
GET /api/v1/patient/dashboard/summary
```

---

## 6. Admin/Staff Management Gaps

### 🔴 Missing Admin Features

**Completely Missing:**
- ❌ Staff approval workflow
- ❌ Pending staff listing
- ❌ Staff rejection functionality
- ❌ Role-based access control

**Required Implementation:**
```typescript
// Missing adminService.ts
class AdminService {
  async getPendingStaff(): Promise<PendingStaffResponse>
  async approveStaff(userId: string): Promise<ApprovalResponse>
  async rejectStaff(userId: string, reason?: string): Promise<RejectionResponse>
}

interface PendingStaff {
  id: string;
  email: string;
  full_name: string;
  role: UserRole;
  staff_approval_status: StaffApprovalStatus;
  created_at: string;
}
```

---

## 7. Response Format Mismatches

### 🔴 Inconsistent Response Handling

**Backend Standard Response:**
```typescript
// From Frontend_Integration.md
{
  "data": {...}, // or specific property like "appointment", "user", etc.
  "message": "Operation completed successfully"
}

// For lists:
{
  "items": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

**Current Frontend Expectation:**
```typescript
// appointmentService.ts - INCONSISTENT
return data.data || [];  // ❌ Sometimes expects 'data', sometimes 'queue'
return response.data.queue || response.data.data || []; // ❌ Inconsistent
```

**Required Standardization:**
```typescript
// All services should handle consistent response format
const handleResponse = (response: any) => {
  if (response.data.items) return response.data.items; // Lists
  if (response.data.data) return response.data.data;   // Single items
  if (response.data.appointment) return response.data.appointment;
  if (response.data.user) return response.data.user;
  return response.data; // Fallback
}
```

---

## 8. Breaking Changes Required

### 🔴 Critical Breaking Changes

1. **Authentication Flow Rewrite**
   - Update all auth endpoints
   - Implement 2-step verification
   - Add staff authentication
   - Update token handling

2. **API Base URL Update**
   ```typescript
   // Current: http://localhost:5000/api/...
   // Required: http://localhost:5000/api/v1/...
   ```

3. **Data Model Overhaul**
   - Update all interfaces to match backend schema
   - Add missing relationships and fields
   - Implement proper enum types

4. **Service Layer Rewrite**
   - appointmentService.ts - Complete rewrite
   - queueService.ts - Complete rewrite  
   - patientAuthService.ts - Major updates
   - Add triageService.ts - New service
   - Add adminService.ts - New service

---

## 9. Implementation Priority Matrix

### 🔴 Priority 1: Critical (Blockers)

1. **Authentication System** - Core functionality broken
   - Update all auth endpoints
   - Implement verification flow
   - Add staff authentication

2. **API Endpoint Corrections** - All API calls failing
   - Update base URLs to include /v1/
   - Correct endpoint paths
   - Standardize response handling

3. **Data Model Updates** - Type mismatches causing errors
   - Update all interfaces to match backend
   - Add missing fields and relationships
   - Implement proper enums

### 🟡 Priority 2: High (Feature Gaps)

1. **Triage System Integration** - Major missing feature
   - Implement triageService.ts
   - Create triage UI components
   - Add decision workflow

2. **OPD Queue System** - Core operations missing
   - Update queueService.ts
   - Add missing queue operations
   - Implement real-time updates

3. **Patient Dashboard** - Incomplete user experience
   - Implement dashboard summary
   - Add queue status display
   - Show appointment information

### 🟢 Priority 3: Medium (Enhancements)

1. **Admin Features** - Staff management
   - Implement admin service
   - Add approval workflow
   - Role-based UI

2. **Error Handling** - Better user experience
   - Standardize error responses
   - Add user-friendly messages
   - Implement retry logic

3. **Real-time Updates** - Enhanced UX
   - WebSocket integration
   - Live queue updates
   - Notification system

---

## 10. Code-Level Implementation Guide

### Step 1: Update API Configuration

```typescript
// data/api.ts - REQUIRED UPDATES
const system_api = {
  auth: {
    // Patient Auth
    register: `${authHost}/auth/register`,           // ✅ CORRECT
    login: `${authHost}/auth/login`,                  // ✅ CORRECT
    logout: `${authHost}/auth/logout`,                // ✅ CORRECT
    
    // Verification
    verifyEmail: (id: string) => `${authHost}/auth/verify/email/${id}`,
    sendSms: (id: string) => `${authHost}/auth/verify/send/${id}`,
    verifySms: (id: string) => `${authHost}/auth/verify/sms/${id}`,
    resend: (id: string) => `${authHost}/auth/verify/resend/${id}`,
    status: (id: string) => `${authHost}/auth/verify/status/${id}`,
    
    // Staff Auth
    registerStaff: `${authHost}/auth/register/staff`,
    loginStaff: `${authHost}/auth/login/staff`,
    me: `${authHost}/auth/me`,
  },
  appointments: {
    create: `${authHost}/appointments`,
    mine: `${authHost}/appointments/mine`,
    pending: `${authHost}/appointments/pending`,
    get: (id: string) => `${authHost}/appointments/${id}`,
    update: (id: string) => `${authHost}/appointments/${id}`,
    cancel: (id: string) => `${authHost}/appointments/${id}/cancel`,
  },
  triage: {
    runBatch: `${authHost}/triage/batches/run`,
    openBatch: `${authHost}/triage/batches/open`,
    batchItems: (id: string) => `${authHost}/triage/batches/${id}/items`,
    overrideDecision: (batchId: string, appointmentId: string) => 
      `${authHost}/triage/batches/${batchId}/items/${appointmentId}/decision`,
    swapQueue: (batchId: string) => `${authHost}/triage/batches/${batchId}/queue/swap`,
    insertQueue: (batchId: string) => `${authHost}/triage/batches/${batchId}/queue/insert`,
    confirm: (batchId: string) => `${authHost}/triage/batches/${batchId}/confirm`,
    finalizedQueue: `${authHost}/triage/batches/queue/finalized`,
    batchQueue: (batchId: string) => `${authHost}/triage/batches/${batchId}/queue`,
    myQueue: `${authHost}/triage/batches/queue/me`,
  },
  opd: {
    queue: {
      today: `${authHost}/opd/queue/today`,
      stats: `${authHost}/opd/queue/stats`,
      next: `${authHost}/opd/queue/next`,
      current: `${authHost}/opd/queue/current`,
      callNext: `${authHost}/opd/queue/call-next`,
      complete: (id: number) => `${authHost}/opd/queue/${id}/complete`,
      updateStatus: (id: number) => `${authHost}/opd/queue/${id}/status`,
      markNoShow: (id: number) => `${authHost}/opd/queue/${id}/no-show`,
      finalizeDay: `${authHost}/opd/queue/finalize-day`,
    },
  },
  patient: {
    dashboard: `${authHost}/patient/dashboard/summary`,
    appointments: `${authHost}/patient/appointments`,
    appointment: (id: string) => `${authHost}/patient/appointments/${id}`,
  },
  admin: {
    pendingStaff: `${authHost}/admin/users/pending-staff`,
    approveStaff: (userId: string) => `${authHost}/admin/users/${userId}/approve`,
    rejectStaff: (userId: string) => `${authHost}/admin/users/${userId}/reject`,
  },
};
```

### Step 2: Update Data Models

```typescript
// types/index.ts - CONSOLIDATED TYPES
export enum UserRole {
  PATIENT = 'PATIENT',
  DOCTOR = 'DOCTOR', 
  OPD_OPERATOR = 'OPD_OPERATOR',
  ADMIN = 'ADMIN'
}

export enum StaffApprovalStatus {
  NOT_REQUIRED = 'NOT_REQUIRED',
  PENDING = 'PENDING',
  APPROVED = 'APPROVED',
  REJECTED = 'REJECTED'
}

export enum TriageDecision {
  APPROVE = 'APPROVE',
  REBOOK = 'REBOOK'
}

export enum FinalDecisionSource {
  AI = 'AI',
  DOCTOR = 'DOCTOR'
}

export enum OpdQueueStatus {
  APPROVED = 'APPROVED',
  IN_PROGRESS = 'IN_PROGRESS',
  COMPLETED = 'COMPLETED',
  UNAVAILABLE = 'UNAVAILABLE',
  NO_SHOW = 'NO_SHOW'
}

export interface User {
  id: string;
  email: string;
  full_name: string;
  phone_number?: string;
  role: UserRole;
  staff_approval_status?: StaffApprovalStatus;
  created_at: string;
  updated_at: string;
}

export interface Patient {
  id: string;
  user_id?: string;
  first_name: string;
  last_name: string;
  gender: 'male' | 'female' | 'other';
  dob: string;
  phone_number: string;
  email: string;
  preferred_contact?: 'email' | 'sms';
  created_at: string;
}

export interface Appointment {
  id: string;
  patient_id: string;
  created_by_user_id: string;
  created_by_role: 'DOCTOR' | 'OPD_OPERATOR';
  medical_description?: string;
  visiting_status: string;
  discharge_type?: string;
  priority_rank?: number;
  severity_score?: number;
  status?: string;
  scheduled_date?: string;
  final_queue_position?: number;
  scheduled_start?: string;
  scheduled_end?: string;
  triage_recommendation?: TriageDecision;
  final_decision?: TriageDecision;
  final_decision_source?: FinalDecisionSource;
  created_at: string;
  updated_at: string;
  patient?: Patient;
}

export interface TriageBatch {
  id: string;
  status: 'OPEN' | 'FINALIZED' | 'CANCELLED';
  scheduled_clinic_date: string;
  capacity_limit?: number;
  decision_window_start?: string;
  decision_window_end?: string;
  triggered_at?: string;
  finalized_at?: string;
  created_at: string;
}

export interface TriageBatchItem {
  id: string;
  appointment_id: string;
  ai_priority_rank?: number;
  ai_severity_score?: number;
  ai_recommendation?: TriageDecision;
  doctor_final_decision?: TriageDecision;
  doctor_final_rank?: number;
  doctor_override_reason?: string;
  queue_position?: number;
  scheduled_start?: string;
  scheduled_end?: string;
  appointment: Appointment;
}

export interface OpdQueue {
  id: number;
  appointment_id: string;
  patient_id: string;
  served_by_user_id?: string;
  queue_position: number;
  queue_label?: string;
  scheduled_date: string;
  estimated_time?: string;
  status: OpdQueueStatus;
  called_at?: string;
  started_at?: string;
  completed_time?: string;
  no_show_marked_at?: string;
  created_at: string;
  appointment: Appointment;
  patient: Patient;
  served_by?: User;
}
```

### Step 3: Service Layer Updates

```typescript
// services/patientAuthService.ts - KEY UPDATES
class PatientAuthService {
  // Add verification methods
  async verifyEmailOTP(verificationId: string, otp: string): Promise<AuthResponse> {
    const response = await patientAxios.post(
      system_api.auth.verifyEmail(verificationId), 
      { otp }
    );
    return response.data;
  }

  async sendSMSOTP(verificationId: string): Promise<AuthResponse> {
    const response = await patientAxios.post(
      system_api.auth.sendSms(verificationId)
    );
    return response.data;
  }

  async verifySMSOTP(verificationId: string, otp: string): Promise<AuthResponse> {
    const response = await patientAxios.post(
      system_api.auth.verifySms(verificationId), 
      { otp }
    );
    return response.data;
  }

  async resendOTP(verificationId: string, channel: string = 'both'): Promise<AuthResponse> {
    const response = await patientAxios.post(
      system_api.auth.resend(verificationId),
      { channel }
    );
    return response.data;
  }

  async getVerificationStatus(verificationId: string): Promise<VerificationStatus> {
    const response = await patientAxios.get(
      system_api.auth.status(verificationId)
    );
    return response.data;
  }
}
```

### Step 4: Add Missing Services

```typescript
// services/triageService.ts - NEW SERVICE
class TriageService {
  async runTriageBatch(): Promise<BatchResponse> {
    const response = await staffAxios.post(system_api.triage.runBatch);
    return response.data;
  }

  async getOpenBatch(): Promise<TriageBatch | null> {
    const response = await staffAxios.get(system_api.triage.openBatch);
    return response.data.batch;
  }

  async getBatchItems(batchId: string, filters?: BatchFilters): Promise<BatchItemsResponse> {
    const response = await staffAxios.get(system_api.triage.batchItems(batchId), {
      params: filters
    });
    return response.data;
  }

  async overrideDecision(
    batchId: string, 
    appointmentId: string, 
    decision: TriageDecision, 
    reason?: string
  ): Promise<OverrideResponse> {
    const response = await staffAxios.patch(
      system_api.triage.overrideDecision(batchId, appointmentId),
      { decision, reason }
    );
    return response.data;
  }

  async confirmBatch(batchId: string): Promise<ConfirmResponse> {
    const response = await staffAxios.post(system_api.triage.confirm(batchId));
    return response.data;
  }
}
```

---

## 11. Testing & Validation

### Required Test Cases

1. **Authentication Flow**
   - Patient registration → Email OTP → SMS OTP → Login
   - Staff registration → Admin approval → Login
   - Token refresh and logout

2. **Appointment Management**
   - Create appointment → Triage processing → Queue assignment
   - Update appointment details
   - Cancel appointment workflow

3. **Triage System**
   - Run batch → Review AI decisions → Doctor overrides → Confirm batch
   - Queue position management
   - Decision override with reasons

4. **OPD Queue Operations**
   - Today's queue display
   - Call next patient workflow
   - Complete/no-show operations
   - Queue statistics

### Validation Checklist

- [ ] All endpoints use `/api/v1/` prefix
- [ ] Authentication tokens properly stored and sent
- [ ] Response formats match backend expectations
- [ ] Error handling covers all HTTP status codes
- [ ] Data models include all required fields
- [ ] Enum types match backend exactly
- [ ] Date/time formats use ISO 8601
- [ ] Pagination implemented for list endpoints

---

## 12. Migration Timeline

### Week 1: Critical Fixes
- Update API configuration
- Fix authentication endpoints
- Update data models
- Basic connectivity testing

### Week 2: Core Features  
- Implement triage service
- Update queue service
- Patient dashboard integration
- Staff authentication

### Week 3: Advanced Features
- Admin functionality
- Real-time updates
- Enhanced error handling
- Performance optimization

### Week 4: Testing & Polish
- Comprehensive testing
- UI/UX refinements
- Documentation updates
- Production deployment

---

## Conclusion

The frontend requires significant updates to align with the backend API. The authentication system needs a complete rewrite, the triage system is entirely missing, and most endpoints are incorrectly configured. However, the frontend architecture is solid and can be updated systematically.

**Immediate Actions Required:**
1. Update API configuration with correct endpoints
2. Implement proper authentication flow with verification
3. Add missing triage system integration
4. Update all data models to match backend schema
5. Standardize response handling across all services

The estimated effort is approximately 3-4 weeks of focused development to bring the frontend into full alignment with the backend requirements.
