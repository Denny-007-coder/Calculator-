// github-api-calculator.js - Requires GitHub Personal Access Token
class GitHubCalculator {
    constructor(username, token) {
        this.username = username;
        this.token = token;
        this.baseURL = 'https://api.github.com';
    }
    
    async fetchUserStats() {
        const headers = {
            'Authorization': `token ${this.token}`,
            'Accept': 'application/vnd.github.v3+json'
        };
        
        try {
            // Get user info
            const userResponse = await fetch(`${this.baseURL}/users/${this.username}`, { headers });
            const userData = await userResponse.json();
            
            // Get repos
            const reposResponse = await fetch(`${this.baseURL}/users/${this.username}/repos`, { headers });
            const reposData = await reposResponse.json();
            
            return this.calculateStats(userData, reposData);
        } catch (error) {
            console.error('Error fetching GitHub data:', error);
        }
    }
    
    calculateStats(userData, reposData) {
        const stats = {
            totalRepos: reposData.length,
            totalStars: reposData.reduce((sum, repo) => sum + repo.stargazers_count, 0),
            totalForks: reposData.reduce((sum, repo) => sum + repo.forks_count, 0),
            averageRepoSize: reposData.reduce((sum, repo) => sum + repo.size, 0) / reposData.length,
            mostPopularRepo: reposData.reduce((max, repo) => 
                repo.stargazers_count > max.stargazers_count ? repo : max, reposData[0])
        };
        
        stats.influenceScore = (stats.totalStars * 2 + stats.totalForks * 3 + stats.totalRepos * 1);
        
        return stats;
    }
}

// Usage example (you'd need to add your token)
// const calculator = new GitHubCalculator('your-username', 'your-token');
// calculator.fetchUserStats().then(stats => console.log(stats));
