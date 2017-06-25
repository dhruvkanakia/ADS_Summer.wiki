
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

import io
df_list= []
for x in links:
    
s=requests.get(x).content
c=pd.read_csv(io.StringIO(s.decode('utf-8')))
df_list.append(c)
full_df=pd.concat(df_list)




2.Below is the code used to add the created csv file into amazon s3


`import botocore.session
for files in uploadFileNames:
    try:
        s3.Object('adsassign1_databucket', files).load()
    except botocore.exceptions.ClientError as e:
        if e.response['Error']['Code'] == "404":
            s3.Object("adsassign1_databucket", files).put(Body=open(files, 'rb'))
            print(files+' uploaded')
            
        else:
            raise
    else:
        exists = True

    print(files+''+' exists')`

## 2nd Ingestion

1. In this file we concatenate the new data that is getting downloaded from the link(in the json) with the previously mentioned csv file.

Below is the code used to concatenate the new files with the old ones.
`
b= list(bucket.objects.all())
l=[(k, k.last_modified) for k in b]
l1= [k for k, v in sorted(l, key= lambda p: p[1], reverse=True)]
key_to_download=l1[0].key
a=key_to_download[3:13]
if os.path.exists(new_file):
    print(file+' exists')
else:
    df_temp=[]
    s3.Bucket('adsassign1_databucket').download_file(key_to_download, key_to_download)
    df=pd.read_csv(key_to_download)
    df_temp.append(df)
    s=requests.get(data['link']).content
    c=pd.read_csv(io.StringIO(s.decode('utf-8')))
    c1=pd.DataFrame(c)
    c1['new_date'] = c1.DATE.map(lambda x: str(x)[0:10])
    df1= c1.loc[(c1['new_date']>a)]
    df_temp.append(df1)
    full_df=pd.concat(df_temp)
    full_df.to_csv(new_file)
`

2. The csv file created is transferred to the s3 with the date it is run at also checking if it is previously present or not.

3. The csv file which was transferred on to amazon is initialized in a dataframe to do Data Exploration.

### Below are the few images attached of the Data Exploration on the most recently uploaded raw file.




        
        
