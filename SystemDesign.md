## Requirements and Use Cases
A user should be able to:
- [ ] Create a new account
- [ ] Search the content based on similarity and receive a list of results sorted by relevance
- [ ] Get the chapter, and book from the search result
- [ ] Save a list of search results to a document in their personal collection
- [ ] View and export the documents in their personal collection

A content creator should be able to:
- [ ] Create a new account
- [ ] Upload a new book


## Objects and Classes
- Users (inherited by:)
  - Admin
  - Content Creator
  - Reader
  - Guest/Anonymous
- Book
  - Chapter
    - Page
      - Paragraph
        - Sentence
          - Word
            - Letter
            - Punctuation
            - Symbol
- Collection (owned by User)
- Search Result
- Search Query
- Search Engine
- Database
- API