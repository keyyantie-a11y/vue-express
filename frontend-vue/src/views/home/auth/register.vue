<script setup>
// import reactive and ref from vue
import { reactive, ref } from 'vue'

// import useRouter from vue router
import { useRouter } from 'vue-router'

// inisialisasi vue router
const router = useRouter()

// import services api
import api from '../../../services/api'

// state user
const user = reactive({
    name: '',
    email: '',
    password: '',
    password_confirmation: ''
})

// state validation
const validation = ref({})

// method register
const register = async () => {
    try {
        await api.post('/api/register', {
            name: user.name,
            email: user.email,
            password: user.password,
            password_confirmation: user.password_confirmation
        })

        // redirect ke halaman login
        router.push({ name: 'login' })

    } catch (error) {
        // assign validation error
        validation.value = error.response?.data || {}
    }
}
</script>

<template>
    <div class="row justify-content-center">
        <div class="col-md-5">
            <div class="card border-0 rounded shadow-sm">
                <div class="card-body">
                    <h4>REGISTER</h4>
                    <hr>

                    <!-- VALIDATION ERROR -->
                    <div v-if="validation.errors" class="mt-2 alert alert-danger">
                        <ul class="mt-0 mb-0">
                            <li v-for="(error, index) in validation.errors" :key="index">
                                {{ error.path }} : {{ error.msg }}
                            </li>
                        </ul>
                    </div>

                    <form @submit.prevent="register">
                        <div class="mb-3">
                            <label class="mb-1 fw-bold">Full Name</label>
                            <input
                                type="text"
                                v-model="user.name"
                                class="form-control"
                                placeholder="Full Name"
                            />
                        </div>

                        <div class="row">
                            <div class="col-md-6 mb-3">
                                <label class="mb-1 fw-bold">Email Address</label>
                                <input
                                    type="email"
                                    v-model="user.email"
                                    class="form-control"
                                    placeholder="Email Address"
                                />
                            </div>

                            <div class="col-md-6 mb-3">
                                <label class="mb-1 fw-bold">Password</label>
                                <input
                                    type="password"
                                    v-model="user.password"
                                    class="form-control"
                                    placeholder="Password"
                                />
                            </div>
                        </div>

                        <div class="mb-3">
                            <label class="mb-1 fw-bold">Confirm Password</label>
                            <input
                                type="password"
                                v-model="user.password_confirmation"
                                class="form-control"
                                placeholder="Confirm Password"
                            />
                        </div>

                        <button type="submit" class="btn btn-primary w-100">
                            REGISTER
                        </button>
                    </form>

                </div>
            </div>
        </div>
    </div>
</template>