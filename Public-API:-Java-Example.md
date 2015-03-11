# OUTDATED!

Here is the Java version of the code. It is a code for a shell/DOS program that would allow you to send a data to a Tangra server. This code will need to be modified before you can use it for your application. It would not work right out of the batch. Additionally, org.json.jar is required.


    package boundless;

    import org.json.JSONObject;
    import org.json.JSONWriter;
    import sun.misc.BASE64Encoder;

    import java.io.BufferedReader;
    import java.io.DataOutputStream;
    import java.io.InputStreamReader;
    import java.io.OutputStream;
    import java.net.HttpURLConnection;
    import java.net.MalformedURLException;
    import java.net.URL;
    import java.util.Scanner;
    import javax.net.ssl.HttpsURLConnection;

    // Code adopted from: http://www.mkyong.com/java/how-to-send-http-request-getpost-in-java/

    public class Main {
        public static void main(String[] args) {

            String testUsername;
            String testPassword;
            String testToken;
            String data;

            System.out.println("Welcome to Boundless!\n");
            System.out.println("Please enter your user name:");

            Scanner s = new Scanner(System.in);
            testUsername = s.next();

            System.out.println("Please enter your password:");
            testPassword = s.next();

            testToken = getToken("http://127.0.0.1:8000", testUsername, testPassword);
            System.out.println("Your token: " + testToken);

            System.out.println("Type in the data:");
            data = s.next();

            postData("http://127.0.0.1:8000", testToken, "test_study", data);
        }

        public static String getToken(String url, String username, String password) {

            String token = "";

            try {
                URL u = new URL(url + "/api/?get=token");
                HttpURLConnection con = (HttpURLConnection)u.openConnection();
                con.setRequestMethod("GET");

                BASE64Encoder encoder = new BASE64Encoder();
                String credential = encoder.encode((username + ":" + password).getBytes());
                con.setRequestProperty("authorization", "Basic " + credential);

            int responseCode = con.getResponseCode();
            BufferedReader in = new BufferedReader(
                    new InputStreamReader(con.getInputStream())
            );

            String inputLine;
            StringBuffer response = new StringBuffer();

            while((inputLine = in.readLine()) != null) {
                response.append(inputLine);
            }

            in.close();
            con.disconnect();

            JSONObject obj = new JSONObject(response.toString());
            if (obj.has("token"))
                token = obj.getString("token");
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                return token;
            }
        }

        public static boolean postData(String url, String token, String study, String Data) {

            boolean success = false;

            try {
                URL u = new URL(url + "/api/");
                HttpURLConnection con = (HttpURLConnection)u.openConnection();

                JSONObject obj = new JSONObject("{ 'study': '" + study + "',       'datum':'" + Data + "', 'timestamp': 'now' }");

                con.setRequestMethod("POST");

                String json = obj.toString();
                con.setRequestProperty("Content-Type", "application/json");
                con.setRequestProperty("authorization", "Token " + token);

                con.setUseCaches(false);
                con.setDoOutput(true);


                OutputStream post = con.getOutputStream();
                post.write(json.getBytes());

                System.out.println(con.getHeaderField(0));
                BufferedReader in = new BufferedReader(
                        new InputStreamReader(con.getInputStream())
                );

                String inputLine;
                StringBuffer response = new StringBuffer();

                while((inputLine = in.readLine()) != null) {
                    response.append(inputLine);
                }

                System.out.println(response);

                in.close();
                post.close();
                con.disconnect();

                success = true;
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                return success;
            }
        }
    }

