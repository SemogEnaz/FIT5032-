<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <h1 class="text-center mb-3">User Information Form</h1>

        <form @submit.prevent="submitForm" class="col-6 offset-3 rounded">

          <p class="mx-1">Name</p>
          <div class="d-flex flex-md-row flex-column justify-content-between gap-2 mb-4">
            <div class="w-md-50 w-100">
              <input
                type="text"
                class="form-control"
                id="firstName"
                placeholder="First Name"
                @blur="() => validateName(true)"
                @input="() => validateName(false)"
                v-model.trim="formData.firstName"
                required
              />
              <div v-if="errors.userName" class="text-danger">{{ errors.userName }}</div>
            </div>

            <div class="w-md-50 w-100">
              <input
                type="text"
                class="form-control"
                id="lastName"
                placeholder="Last Name"
                v-model.trim="formData.lastName"
                required
              />
            </div>
          </div>

          <p class="mx-1">Email & Password</p>
          <input
            type="email"
            class="form-control"
            id="username"
            placeholder="email@example.com"
            v-model.trim="formData.email"
            @blur="() => validateEmail(true)"
            @input="() => validateEmail(false)"
            required
          />
          <div v-if="errors.email" class="text-danger">{{ errors.email }}</div>

          <input
            type="password"
            class="form-control"
            id="password"
            placeholder="Password"
            v-model="formData.password"
            required
            @blur="() => validatePassword(true)"
            @input="() => validatePassword(false)"
            minlength="8"
            maxlength="64"
          />
          <div v-if="errors.password" class="text-danger">{{ errors.password }}</div>

          <input
            type="password"
            class="form-control"
            :class="isPasswordsMatch ? 'mb-4' : ''"
            id="confirmPassword"
            placeholder="Confirm Password"
            v-model="formData.confirmPassword"
            @blur="() => validateConfirmPassword(true)"
            @input="() => validateConfirmPassword(false)"
          />
          <p v-if="!isPasswordsMatch" class="form-text text-danger mb-4">Passwords do not match.</p>
          <div v-if="errors.confirmPassword" class="text-danger mb-2">{{ errors.confirmPassword }}</div>

          <p class="mx-1">Other Information</p>
          <div class="form-check">
            <input
              type="checkbox"
              class="form-check-input"
              id="isAustralian"
              v-model="formData.isAustralian"
              @change="() => validateResident(true)"
              @blur="() => validateResident(true)"
              required
            />
            <label for="isAustralian" class="form-check-label">Australian Resident?</label>
          </div>
          <div v-if="errors.isAustralian" class="text-danger mb-2">{{ errors.isAustralian }}</div>

          <select
            class="form-select"
            id="gender"
            v-model="formData.gender"
            @change="() => validateGender(true)"
            @blur="() => validateGender(true)"
            required>
            <option value="" disabled>Gender</option>
            <option value="male">Male</option>
            <option value="female">Female</option>
            <option value="other">Other</option>
          </select>
          <div v-if="errors.gender" class="text-danger mb-2">{{ errors.gender }}</div>

          <textarea
            class="form-control"
            id="reason"
            rows="3"
            v-model.trim="formData.reason"
            placeholder="Reason for joining"
            @blur="() => validateReason(true)"
            @input="() => validateReason(false)"
          ></textarea>
          <div v-if="errors.reason" class="text-danger mb-3">{{ errors.reason }}</div>

          <div class="d-flex flex-md-row flex-column gap-2">
            <button type="submit" class="btn btn-primary w-md-50 w-100">Submit</button>
            <button type="button" class="btn btn-secondary w-md-50 w-100" @click="clearForm">Clear</button>
          </div>
        </form>
      </div>
    </div>

    <!-- Cards -->
    <div class="row mt-5" v-if="submittedCards.length">
      <div class="d-flex flex-wrap justify-content-start">
        <div v-for="(card, index) in submittedCards" :key="index" class="card m-2" style="width: 18rem;">
          <div class="card-header">User Information</div>
          <ul class="list-group list-group-flush">
            <li class="list-group-item">Name: {{ card.firstName }} {{ card.lastName }}</li>
            <li class="list-group-item">Email: {{ card.email }}</li>
            <li class="list-group-item">Australian Resident: {{ card.isAustralian ? 'Yes' : 'No' }}</li>
            <li class="list-group-item">Gender: {{ card.gender }}</li>
            <li class="list-group-item">Reason: {{ card.reason }}</li>
          </ul>
        </div>

        <!-- PrimeVue DataTable bound to same data -->
        <DataTable :value="submittedCards" class="my-5">
          <Column field="firstName" header="First Name" />
          <Column field="lastName" header="Last Name" />
          <Column field="email" header="Email" />
          <Column header="Resident" :field="row => (row.isAustralian ? 'Yes' : 'No')" />
          <Column field="gender" header="Gender" />
          <Column field="reason" header="Reason" />
        </DataTable>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
// ✅ Correct PrimeVue imports:
import DataTable from 'primevue/datatable'
import Column from 'primevue/column'

const defaultFormData = {
  firstName: '',
  lastName: '',
  email: '',
  password: '',
  confirmPassword: '',
  isAustralian: false,
  reason: '',
  gender: '' // placeholder is value=""
}

const errors = ref({
  userName: null,
  password: null,
  email: null,
  confirmPassword: null,
  isAustralian: null,
  gender: null,
  reason: null
})

const formData = ref({ ...defaultFormData })
const submittedCards = ref([formData])

// Name validation (first name only for now)
const validateName = (blur) => {
  const name = formData.value.firstName?.trim() || ''
  if (name.length < 3) {
    if (blur) errors.value.userName = 'Name must be at least 3 characters'
  } else {
    errors.value.userName = null
  }
}

// Strong password rules
const validatePassword = (blur) => {
  const password = formData.value.password || ''
  const minLen = 8
  const hasUppercase = /[A-Z]/.test(password)
  const hasLowercase = /[a-z]/.test(password)
  const hasNumber = /\d/.test(password)
  const hasSpecialChar = /[!@#$%^&*()\-_=+[\]{};:'",.<>/?\\|`~]/.test(password)

  if (password.length < minLen) {
    if (blur) errors.value.password = `Password must be at least ${minLen} characters long.`
  } else if (!hasUppercase) {
    if (blur) errors.value.password = 'Password must contain at least one uppercase letter.'
  } else if (!hasLowercase) {
    if (blur) errors.value.password = 'Password must contain at least one lowercase letter.'
  } else if (!hasNumber) {
    if (blur) errors.value.password = 'Password must contain at least one number.'
  } else if (!hasSpecialChar) {
    if (blur) errors.value.password = 'Password must contain at least one special character.'
  } else {
    errors.value.password = null
  }
}

const validateEmail = (blur) => {
  const email = formData.value.email?.trim() || ''
  // simple RFC-ish email check
  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/
  if (!email) {
    if (blur) errors.value.email = 'Email is required.'
  } else if (!pattern.test(email)) {
    if (blur) errors.value.email = 'Please enter a valid email address.'
  } else {
    errors.value.email = null
  }
}

const validateConfirmPassword = (blur) => {
  const pwd = formData.value.password || ''
  const confirm = formData.value.confirmPassword || ''
  if (!confirm) {
    if (blur) errors.value.confirmPassword = 'Please confirm your password.'
  } else if (pwd !== confirm) {
    if (blur) errors.value.confirmPassword = 'Passwords do not match.'
  } else {
    errors.value.confirmPassword = null
  }
}

const validateResident = (blur) => {
  const resident = !!formData.value.isAustralian
  if (!resident) {
    if (blur) errors.value.isAustralian = 'You must confirm residency.'
  } else {
    errors.value.isAustralian = null
  }
}

const validateGender = (blur) => {
  const gender = formData.value.gender
  if (!gender) {
    if (blur) errors.value.gender = 'Please select your gender.'
  } else {
    errors.value.gender = null
  }
}

const validateReason = (blur) => {
  const reason = formData.value.reason?.trim() || ''
  const minLen = 10
  if (!reason) {
    if (blur) errors.value.reason = 'Reason is required.'
  } else if (reason.length < minLen) {
    if (blur) errors.value.reason = `Please provide at least ${minLen} characters.`
  } else {
    errors.value.reason = null
  }
}

// Confirm password match (kept for live inline hint)
const isPasswordsMatch = computed(() =>
  formData.value.confirmPassword === '' ||
  formData.value.password === formData.value.confirmPassword
)

const submitForm = () => {
  // run all validators in "blur" mode to show messages if needed
  validateName(true)
  validatePassword(true)
  validateEmail(true)
  validateConfirmPassword(true)
  validateResident(true)
  validateGender(true)
  validateReason(true)

  // block submit if any errors or mismatched passwords
  if (
    errors.value.userName ||
    errors.value.password ||
    errors.value.email ||
    errors.value.confirmPassword ||
    errors.value.isAustralian ||
    errors.value.gender ||
    errors.value.reason ||
    !isPasswordsMatch.value
  ) return

  submittedCards.value.push({ ...formData.value })
  clearForm()
}

const clearForm = () => {
  formData.value = { ...defaultFormData }
  errors.value = {
    userName: null,
    password: null,
    email: null,
    confirmPassword: null,
    isAustralian: null,
    gender: null,
    reason: null
  }
}
</script>

<style scoped>
* { padding: 0; }
form > * { margin: 3% 0%; }

.card {
  border: 1px solid #ccc;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.card-header {
  background-color: #275FDA;
  color: white;
  padding: 10px;
  border-radius: 10px 10px 0 0;
}
.list-group-item { padding: 10px; }
</style>
