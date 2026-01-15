<template>
  <div>
    <h2 class="heading">Contribution Data Table</h2>
    <p v-if="loading">Loading data, please wait...</p>
    <p v-if="error" class="error-message">{{ error }}</p>

    <table v-else-if="contributions.length" class="table">
      <thead>
        <tr>
          <th>ID</th>
          <th>Employer</th>
          <th>Points</th>
          <th>Stars</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="contribution in contributions" :key="contribution.id">
          <td>{{ contribution.id }}</td>
          <td>{{ contribution.employer }}</td>
          <td>{{ contribution.points }}</td>
          <td>{{ contribution.star }}</td>
        </tr>
      </tbody>
    </table>
    
    <p v-else>No data found.</p>
  </div>
</template>

<script>
import axios from 'axios'; 

export default {
  name: 'DataTable',
  data() {
    return {
      contributions: [],
      loading: true, 
      error: null,
    };
  },
  mounted() {
    this.fetchData();
  },
  methods: {
    async fetchData() {
      try {
        const response = await axios.get('http://localhost:3000/contribution');
        this.contributions = response.data; 
      } catch (error) {
        console.error('Error fetching data:', error);
        this.error = 'Failed to load data from the API.'; 
      }
    },
  },
};
</script>