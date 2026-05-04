<template>
  <div class="container mt-5">

    <h2 class="text-center mb-4">Employee POST</h2>

    <div class="card shadow p-4">
      <form @submit.prevent="postEmp">

        <div class="mb-3">
          <label class="form-label">Name</label>
          <input 
            type="text" 
            class="form-control" 
            placeholder="Enter name" 
            v-model="employee.name" 
          />
        </div>

        <div class="mb-3">
          <label class="form-label">Department</label>
          <input 
            type="text" 
            class="form-control" 
            placeholder="Enter department" 
            v-model="employee.department" 
          />
        </div>

        <div class="mb-3">
          <label class="form-label">Designation</label>
          <input 
            type="text" 
            class="form-control" 
            placeholder="Enter designation" 
            v-model="employee.designation" 
          />
        </div>

        <div class="mb-3">
          <label class="form-label">Salary</label>
          <input 
            type="number" 
            class="form-control" 
            placeholder="Enter salary" 
            v-model="employee.salary" 
          />
        </div>

        <button type="submit" class="btn btn-primary w-100">
          Add Employee
        </button>

      </form>
    </div>

  </div>
</template>

<script>
import axios from "axios";

const API = "https://69e7517d68208c1debe8acfa.mockapi.io/api/EmployeeName";

export default {
  name: "PostEmployee",

  data() {
    return {
      employee: {
        name: "",
        department: "",
        designation: "",
        salary: ""
      }
    };
  },

  methods: {
    postEmp() {
      axios.post(API, this.employee)
      .then(res => {
        console.log(res.data);

        alert("Employee added successfully");

        this.employee = {
          name: "",
          department: "",
          designation: "",
          salary: ""
        };
      })
      .catch(err => console.log(err));
    }
  }
};
</script>