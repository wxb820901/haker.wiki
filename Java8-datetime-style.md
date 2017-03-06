
    public static void main(String args[]){

//        System.out.println(Instant.parse( "2015-08-20T08:26:21.000Z" )
//                .);

        System.out.println(Instant.parse("2017-02-18T00:00:00.000Z").toString());
        System.out.println(Instant.parse("2017-02-18T00:00:00.000Z").getEpochSecond());

        System.out.println(DateTimeFormatter.ISO_INSTANT.parse("2017-02-18T00:00:00.000Z"));
        System.out.println(DateTimeFormatter.ISO_INSTANT.parse("2017-02-18T00:00:00.000Z").getLong(ChronoField.INSTANT_SECONDS));


        System.out.println(convertISODate("2017-02-18T00:00:00.000Z"));
    }