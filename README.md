# Lucy1315.github.io
python challenge


from flask import Flask, render_template, request
import requests
from bs4 import BeautifulSoup

app = Flask(__name__)

def scrape_berlin_startup_jobs():
    """
    Scrapes job listings from berlinstartupjobs.com.
    """
    url = "https://berlinstartupjobs.com/engineering/"
    headers = {
        "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
    }
    try:
        response = requests.get(url, headers=headers)
        response.raise_for_status()
    except requests.exceptions.RequestException as e:
        print(f"Error fetching {url}: {e}")
        return []

    soup = BeautifulSoup(response.content, 'html.parser')
    jobs = []
    
    job_elements = soup.find_all('li', class_='bjs-jlid')

    for job_element in job_elements:
        title_element = job_element.find('h4', class_='bjs-jlid__h').find('a')
        company_element = job_element.find('a', class_='bjs-jlid__b')
        description_element = job_element.find('div', class_='bjs-jlid__description')
        
        title = title_element.text.strip() if title_element else 'N/A'
        link = title_element['href'] if title_element else 'N/A'
        company = company_element.text.strip() if company_element else 'N/A'
        description = description_element.text.strip() if description_element else 'N/A'
        
        if link != 'N/A':
            jobs.append({
                'company': company,
                'title': title,
                'description': description,
                'link': link
            })
        
    return jobs

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/search', methods=['POST'])
def search():
    search_term = request.form.get('search_term')
    jobs = scrape_berlin_startup_jobs() # Search term is not used yet
    return render_template('results.html', jobs=jobs, search_term=search_term)

if __name__ == '__main__':
    app.run(debug=True)
