import requests
from bs4 import BeautifulSoup

def test_wiki_page_content():
    # Replace with your actual Wiki page URL
    url = "https://github.com/microsoft/cloudcloak/wiki/Sample-Page"
    response = requests.get(url)
    assert response.status_code == 200

    soup = BeautifulSoup(response.text, 'html.parser')
    
    # Check the title
    assert "Sample Page" in soup.title.string
    
    # Check for required sections/headers
    required_headers = ["Introduction", "Usage", "Examples", "References"]
    page_text = soup.get_text()
    for header in required_headers:
        assert header in page_text

    # Check for at least one code block
    assert soup.find('pre') is not None
