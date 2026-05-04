<template>
  <div class="container mt-5">

    <h2 class="text-center mb-4">Update Employee (PUT)</h2>

    <div class="card shadow p-4">

      <!-- TABLE -->
      <table class="table table-bordered table-striped table-hover text-center">
        <thead class="table-dark">
          <tr>
            <th>Name</th>
            <th>Department</th>
            <th>Designation</th>
            <th>Salary</th>
            <th>Action</th>
          </tr>
        </thead>

        <tbody>
          <tr v-for="emp in employees" :key="emp.id">
            <td>{{ emp.name }}</td>
            <td>{{ emp.department }}</td>
            <td>{{ emp.designation }}</td>
            <td>{{ emp.salary }}</td>
            <td>
              <button class="btn btn-warning btn-sm" @click="editEmp(emp)">
                Edit
              </button>
            </td>
          </tr>
        </tbody>
      </table>

      <!-- EDIT FORM -->
      <div v-if="editData.id" class="mt-4">
        <h5 class="mb-3 text-center">Edit Employee</h5>

        <div class="mb-2">
          <input v-model="editData.name" class="form-control" placeholder="Name" />
        </div>

        <div class="mb-2">
          <input v-model="editData.department" class="form-control" placeholder="Department" />
        </div>

        <div class="mb-2">
          <input v-model="editData.designation" class="form-control" placeholder="Designation" />
        </div>

        <div class="mb-3">
          <input v-model="editData.salary" type="number" class="form-control" placeholder="Salary" />
        </div>

        <button class="btn btn-success w-100" @click="updateEmp">
          Update Employee
        </button>
      </div>

    </div>
  </div>
</template>

<script>
import axios from "axios";

const API = "https://69e7517d68208c1debe8acfa.mockapi.io/api/EmployeeName";

export default {
  name: "UpdateEmployee",

  data() {
    return {
      employees: [],
      editData: {
        id: null,
        name: "",
        department: "",
        designation: "",
        salary: ""
      }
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
    },

    editEmp(emp) {
      this.editData = { ...emp };
    },

    updateEmp() {
      axios.put(`${API}/${this.editData.id}`, this.editData)
      .then(() => {
        alert("Employee updated successfully");

        this.getEmployees();

        this.editData = {
          id: null,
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