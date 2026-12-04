# API Integration Report

## 1. GitHub REST API

- API: https://api.github.com/users/pranshukaushish-lab
- Tool used: curl
- Data format: JSON
- File: github_profile.json

### Extracted Information

- GitHub Username: pranshukaushish-lab
- Name: Pranshu Kaushish
- Profile URL: https://github.com/pranshukaushish-lab

## 2. JSONPlaceholder API

- API: https://jsonplaceholder.typicode.com/posts
- Tool used: curl
- Data format: JSON
- File: posts.json

### Data Extraction

- Extracted the first 10 post titles using jq.
- Counted the total number of posts using jq.
- Stored the complete API response in posts.json.

## 3. Tools Used

- curl: To send HTTP requests and download API responses.
- jq: To parse, filter, and extract JSON data.

## 4. Conclusion

This exercise helped me understand REST APIs, HTTP requests,
JSON data handling, and command-line data extraction using jq.
