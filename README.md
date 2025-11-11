# Family History App

A child-friendly web application for discovering and learning about ancestors using the FamilySearch API.

## Features

- 🎲 Random ancestor selection with generation-based prioritization
- 👵👴 Child-friendly interface matching FamilySearch.org design
- 📸 Photo gallery support (up to 10 photos per ancestor)
- 📖 Auto-generated life stories with proper gender pronouns
- 🔐 Secure access token management with localStorage
- 🎯 Prioritizes great-grandparents, then 2nd great, then 3rd great-grandparents

## How to Use

1. **Start the Local Server:**
   ```bash
   cd "c:/Users/BradMorgan/OneDrive - Church of Jesus Christ/Python Projects/family_history_app"
   python -m http.server 8000
   ```

2. **Open in Browser:**
   Navigate to `http://localhost:8000/`

3. **Configure:**
   - Enter your Starting Person ID (default: KWXM-VQ8)
   - Access token is stored in localStorage (default token provided)

4. **Discover:**
   Click "🎲 Meet a Random Ancestor!" to discover an ancestor with photos

## API Information

- Uses FamilySearch Beta API endpoint: `https://apibeta.familysearch.org`
- Requires a valid FamilySearch access token
- Fetches up to 8 generations of ancestors
- Only displays ancestors with at least one photo and biographical information

## Technical Details

- Single-page HTML application
- No external dependencies required
- Uses vanilla JavaScript with async/await
- FamilySearch.org inspired design (#87b940 green theme)
- Gender-based pronoun system (he/she/they)
- Generation calculation using log2 of ascendancy number

## Requirements

- Python 3.x (for local server)
- Modern web browser with JavaScript enabled
- FamilySearch access token

## File Structure

```
family_history_app/
├── index.html          # Main application file
├── CLAUDE.md          # Development notes
└── README.md          # This file
```

## Notes

- Access tokens expire and will prompt for renewal when needed
- Photos are limited to 10 per ancestor for performance
- Lifespan calculations handle year ranges (YYYY-YYYY format)
- Selection prioritizes closer generations (3-5) for relevance
