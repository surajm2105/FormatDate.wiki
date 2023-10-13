Welcome to the FormatDate wiki!

String olddate=sim.getExpiredOn();
SimpleDateFormat existingdf=new SimpleDateFormat("dd-mm-yyyy");
Date date=existingdf.parse(olddate);
SimpleDateFormat newformat=new SimpleDateFormat("yyyy-mm-dd");
String newDateType=newformat.format(date);
