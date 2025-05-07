Welcome to the AWS-COMMANDS- wiki!
aws s3 cp "s3://hccompanies/HCCompanies (Main Plant)/" ./downloads \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_HCCompanies (Main Plant)_Hourly_20250506*"


aws s3 cp "s3://hccompanies-1/HCCompanies2 (Satellite Plant)/" ./downloads \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_HCCompanies2 (Satellite Plant)_Hourly_20250506*"

aws s3 cp "s3://hccompanies-3/HC Companies 3 (Front Office)/" ./downloads \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_HC Companies 3 (Front Office)_Hourly_20250506*"



aws s3 cp "s3://hccompanies/HCComp4 (Main Plant Middle)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_HCComp4 (Main Plant Middle)_Hourly_20250506*"





aws s3 cp "s3://ingalls1/Ingalls #1 (North)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_Ingalls #1 (North)_Hourly_20250506*"



aws s3 cp "s3://ingalls2/Ingalls #2 (Blast Hall)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_Ingalls #2 (Blast Hall)_Hourly_20250506*"



aws s3 cp "s3://ingalls3/Ingalls #3 (West)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_Ingalls #3 (West)_Hourly_20250506*"


aws s3 cp "s3://ingalls4/Ingalls #4 (Central)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_Ingalls #4 (Central)_Hourly_20250506*"




aws s3 cp "s3://ingalls5/Ingalls #5 (South)/" ./downloads/ \
  --recursive \
  --exclude "*" \
  --include "Regal PTS_Ingalls #5 (South)_Hourly_20250506*"
