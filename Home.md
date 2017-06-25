
# Assignment 1


Hi, our name is Dhruv Kanakia and Akil Ranjendiran and we belong to TEAM 5.

In this Assignment we have worked on NOAA dataset (https://www.ncdc.noaa.gov/cdo-web/datatools/lcd). The state in which we have done our analysis is California. 

## STEPS to follow while running the code:
a. INITIAL INGESTION 
b. 2nd Ingestion
c. Wrangling

## The workflow of the process being:

### Initial Ingestion: 
1. Downloading 46 years of data from the website(https://www.ncdc.noaa.gov/cdo-web/datatools/lcd) and storing it on s3 as well as local system. 
Below is the code we have used to concatenate the 46 years data into a csv file

`
import io
df_list= []
for x in links:
    
s=requests.get(x).content
c=pd.read_csv(io.StringIO(s.decode('utf-8')))
df_list.append(c)
full_df=pd.concat(df_list)
`



2.Below is the code used to add the created csv file into amazon s3

`import botocore.session`
`for files in uploadFileNames:`
    `try:`
        `s3.Object('adsassign1_databucket', fi`les).load()
    except botocore.exceptions.ClientError as e:
        if e.response['Error']['Code'] == "404":
            s3.Object("adsassign1_databucket", files).put(Body=open(files, 'rb'))
            print(files+' uploaded')    
        else:
            raise
    else:
        exists = True

    print(files+''+' exists')


### Ingestion:
