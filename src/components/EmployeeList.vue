<template>
  <div class="container mt-5">
    
    <h2 class="text-center mb-4">Employee List (GET)</h2>

    <div class="card shadow p-3">
      <table class="table table-bordered table-striped table-hover text-center">
        
        <thead class="table-dark">
          <tr>
            <th>Name</th>
            <th>Department</th>
            <th>Designation</th>
            <th>Salary</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="emp in employees" :key="emp.id">
            <td>{{ emp.name }}</td>
            <td>{{ emp.department }}</td>
            <td>{{ emp.designation }}</td>
            <td>{{ emp.salary }}</td>
          </tr>
        </tbody>

      </table>
    </div>

  </div>
</template>

<script>
import axios from "axios";

const API = "https://69e7517d68208c1debe8acfa.mockapi.io/api/EmployeeName";

export default {
  name: "EmployeeList",

  data() {
    return {
      employees: []
    };
  },

  mounted() {
    this.getEmployees();
  },

  methods: {
    getEmployees() {
      axios.get(API)
        .then(res => {
          this.employees = res.data;
        })
        .catch(err => console.log(err));
    }
  }
};
</script>