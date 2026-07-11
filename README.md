[Jobstreet Job Scraper](https://apify.com/easyapi/jobstreet-job-scraper?fpr=data)

Scrape job listings from JobStreet across multiple Asia-Pacific countries! Extract detailed job information including titles, companies, salaries, and work arrangements. Perfect for regional job market analysis and recruitment tracking.

## Supported Countries 🗺️

The actor supports JobStreet domains across 8 countries:

- 🇦🇺 Australia ([www.seek.com.au](http://www.seek.com.au))
- 🇭🇰 Hong Kong (hk.jobsdb.com)
- 🇮🇩 Indonesia (id.jobstreet.com)
- 🇲🇾 Malaysia (my.jobstreet.com)
- 🇳🇿 New Zealand ([www.seek.co.nz](http://www.seek.co.nz))
- 🇵🇭 Philippines (ph.jobstreet.com)
- 🇸🇬 Singapore (sg.jobstreet.com)
- 🇹🇭 Thailand (th.jobsdb.com)

## Features ✨

- Multi-country job data extraction
- Support for multiple search URLs
- Configurable maximum number of results
- Built-in proxy rotation support
- Handles pagination automatically
- Remote work and location information included
- Real-time data extraction
- Region-specific salary information

## Output Data Structure 📊

The actor provides comprehensive job information including:

- Job ID and title
- Company information (name, ID, description, logo)
- Salary details (in local currency when available)
- Location and country
- Work type and arrangement
- Job description and bullet points
- Classification categories
- Posting date and expiration status
- Source URL and scraping timestamp

## Usage Tips 💪

1. Provide one or more JobStreet search URLs in the input
2. Set maximum items limit if needed
3. Configure proxy settings for better reliability
4. Results are stored in JSON format for easy processing

## Input Parameters 🎯

- `jobSearchUrls`: Array of JobStreet search URLs to scrape
- `maxItems`: Maximum number of jobs to scrape (optional)
- `proxyConfiguration`: Proxy settings (optional)

### Input Example

A full explanation of an input example in JSON.

```
{
    "jobSearchUrls": [
        "https://ph.jobstreet.com/ai-jobs-in-accounting/full-time"
    ],
    "scrapeJobDescription": false,
    "maxItems": 50
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "jobSearchUrl": "https://ph.jobstreet.com/ai-jobs-in-accounting/full-time",
        "jobId": "84033846",
        "title": "Senior Accountant | Permanent WFH | Night Shift | Day 1 HMO",
        "company": {
            "name": "EMAPTA",
            "id": "60239030",
            "description": "Emapta",
            "logo": "https://bx-branding-gateway.cloud.seek.com.au/7895f0e9-844d-4d16-af1b-aff9241c65eb.1/serpLogo"
        },
        "salary": "",
        "location": "Makati City, Metro Manila",
        "country": "PH",
        "workTypes": [
            "Full time"
        ],
        "workArrangement": "Remote",
        "description": "As a Senior Accountant, you will support the full-cycle accounting operations for a trailblazer in AI innovation.",
        "bulletPoints": [],
        "classifications": [
            {
                "main": "Accounting",
                "sub": "Financial Accounting & Reporting"
            }
        ],
        "postDate": "2025-05-06T11:07:22Z",
        "postDateDisplay": "13d ago",
        "sourceUrl": "https://ph.jobstreet.com/ai-jobs-in-accounting/full-time",
        "scrapedAt": "2025-05-20T02:00:43.874Z",
        "jobDescriptionHtml": "<div class=\"x3iy8f0 _1xd6mbw0\"><p><strong>Crunch Numbers for a Cause that Changes Cities</strong><br> <br>In the fast-evolving world of AI and spatial analytics, your role as an accountant becomes mission-critical. Think journal entries that power justice, reconciliations that refine cityscapes, and spreadsheets that shape smarter streets. Global impact starts here!<br> <br><strong>What You'll Be Doing</strong><br> <br>Be part of our client's team as a <strong>Senior Accountant</strong> and support the full-cycle accounting operations for a trailblazer in AI innovation. You'll collaborate with global teams, own the close process, and lead initiatives that fuel smarter systems and cleaner data.<br> <br><strong>Quick Look at the Opportunity</strong><br> <br>Employment Type: Full-time<br> <br>Shift: Monday to Friday | 11:00 PM to 8:00 AM<br> <br>Salary: PHP 80,000 to PHP 150,000<br> <br>Work Setup: Permanent Work from Home<br> <br><strong>Why This Role is Smarter and Better</strong><br> </p><ul><li>Day 1 HMO coverage with free dependent</li><li>Competitive Salary Package</li><li>Night differential pay to maximize your earnings</li><li>Permanent WFH arrangement</li><li>Prime office location (Easy access to MRT stations, restaurants, and banks)</li><li>Fixed weekends off</li><li>Fully customized Emapta laptop with peripherals</li><li>Unlimited upskilling through Emapta Academy courses (Want to know more? Visit <strong>https://bit.ly/EmaptaTrainingCalendar</strong>)</li><li>Free 24/7 access to our office gyms (Ortigas and Makati) with a free physical fitness trainer!</li><li>Exclusive Emapta Lifestyle perks (hotel and restaurant discounts, and more!)</li><li>Unlimited opportunities for employee referral incentives across the organization</li><li>Standard government and Emapta benefits</li><li>Total of 20 annual leaves to be used on your own discretion (including 5 credits convertible to cash)</li><li>Fun engagement activities for employees</li><li>Mentorship and exposure to global leaders and teams</li><li>Career growth opportunities</li><li>Diverse and supportive work environment</li></ul><p><strong>What We're Looking For</strong><br> </p><ul><li>Bachelor's degree in Accounting or a related field</li><li><strong>At least 3 years of relevant accounting experience (CPA is a plus)</strong></li><li>Experience with Big 4 firms is a plus</li><li><strong>Strong understanding of US GAAP</strong></li><li>Ability to thrive in a fast-paced environment while balancing monthly responsibilities and multiple projects</li><li>Excellent written and verbal communication skills, with the ability to collaborate cross-functionally and lead accounting-focused initiatives</li><li>Proven track record in accounting functions such as month-end closings, audits, schedule preparation, account reconciliations, and variance analysis</li><li>Eagerness to learn and take on new responsibilities across all areas of accounting</li><li>Experience with NetSuite is preferred but not required</li><li>Advanced Excel skills, including maintaining complex spreadsheets and using advanced formulas</li></ul><p><strong>What You'll Own and Lead</strong><br> </p><ul><li>Execute the full-cycle general ledger financial close process in accordance with US GAAP</li><li>Post journal entries, reconcile accounts, and conduct flux and trend analyses</li><li>Focus on key areas including general ledger, payroll, cost of goods sold, inventory, and accounts receivable</li><li>Prepare schedules, supporting documents, and variance analyses for management</li><li>Identify and resolve accounting issues while optimizing and automating processes</li><li>Collaborate with cross-functional teams on departmental projects and process improvements</li><li>Support internal and external audit activities by preparing documentation and addressing inquiries</li><li>Ensure accuracy, timeliness, and quality of all accounting deliverables</li><li>Provide assistance in general accounting matters and special projects as assigned</li><li>Coordinate with the Accounting Manager to draft and implement scalable accounting policies and procedures</li></ul><p><strong>About the Game-Changer You'll Work With</strong><br> <br>Our client, Hayden AI, is a <strong>global leader in artificial intelligence and spatial analytics</strong>, powering smart cities through computer vision and machine learning. Known for its privacy-first mobile perception platform, Hayden AI helps governments enforce traffic laws and plan smarter infrastructures. A four-time <strong>GovTech 100</strong> awardee and <strong>TIME's Top GreenTech Company of 2024</strong>, Hayden is committed to ethical AI, real-world impact, and building safer, more sustainable communities. Their work is transforming urban mobility-one bus lane, one dataset at a time.<br> <br><strong>Welcome to Emapta Philippines!</strong><br> <br>Join a team that values camaraderie, excellence, and growth. Recognized as one of the <strong>Top 20 Dream Companies of Filipinos in 2024</strong>, Emapta stands proudly alongside industry giants, offering stability and exciting career opportunities. Your career flourishes here with competitive compensation, international clients, and a work culture focused on collaboration and innovation. Work with global clients across industries, supported by a stable foundation and like-minded professionals passionate about making an impact. We empower your success with opportunities for personal and professional development in an inclusive environment. <strong>Apply now</strong> and be part of the #EmaptaEra!<br> </p></div>"
    },
    ...
]
```

## Related Actors

- 🎯 [Naukri Jobs Scraper](https://apify.com/easyapi/naukri-jobs-scraper) - Extract detailed job listings from India's leading job portal with comprehensive information.
- 🎯 [hh.ru Job Scraper](https://apify.com/easyapi/hh-ru-job-scraper) - Scrape job listings from HeadHunter Russia with detailed salary and company information.
- 🎯 [TotalJobs Scraper](https://apify.com/easyapi/totaljobs-scraper) - Extract job listings with detailed information from UK's leading job site.
- 🌴 [Jungle Job Scraper](https://apify.com/easyapi/jungle-job-scraper) - Scrape job listings from Welcome to the Jungle with comprehensive details.
- 🔍 [FlexJobs Job Search Scraper](https://apify.com/easyapi/flexjobs-job-search-scraper) - Extract remote and flexible job opportunities with detailed information.
- 🔍 [BuiltIn Jobs Scraper](https://apify.com/easyapi/builtin-jobs-scraper) - Scrape tech and startup job listings with comprehensive company details.
- 🎯 [Dice.com Job Scraper](https://apify.com/easyapi/dice-com-job-scraper) - Extract tech job listings with detailed salary and company information.
- 🔍 [Indeed Jobs Scraper](https://apify.com/easyapi/indeed-jobs-scraper) - Scrape detailed job listings including salaries and company information.
- 🏥 [PracticeLink Job Scraper](https://apify.com/easyapi/practicelink-job-scraper) - Extract physician and healthcare job postings with detailed information.
- 🎯 [Shine.com Jobs Scraper](https://apify.com/easyapi/shine-com-jobs-scraper) - Collect comprehensive job data from India's leading job portal.
- 🔍 [Foundit Jobs Scraper](https://apify.com/easyapi/foundit-jobs-scraper) - Extract job listings from Foundit.in with detailed position information.
- 🇳🇴 [Finn.no Jobs Scraper](https://apify.com/easyapi/finn-no-jobs-scraper) - Scrape job listings from Norway's largest marketplace.
- 🇪🇸 [InfoJobs Job Scraper](https://apify.com/easyapi/infojobs-job-scraper) - Extract job listings from Spain's leading job portal.
- 🎯 [Xing Jobs Scraper](https://apify.com/easyapi/xing-jobs-scraper) - Scrape job listings from Xing.com with detailed information.
- 🌟 [Naukrigulf Jobs Scraper](https://apify.com/easyapi/naukrigulf-jobs-scraper) - Extract job listings from the leading job portal in the Gulf region.
- 🔍 [SimplyHired Job Scraper](https://apify.com/easyapi/simplyhired-job-scraper) - Extract job listings with advanced filtering capabilities.