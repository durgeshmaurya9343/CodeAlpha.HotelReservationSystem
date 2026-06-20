#import java.util.*;

public class HotelReservationSystem {

    static Scanner sc = new Scanner(System.in);

    static int[] roomNumbers = {101, 102, 201, 202, 301};
    static String[] roomTypes = {"Standard", "Standard", "Deluxe", "Deluxe", "Suite"};
    static boolean[] available = {true, true, true, true, true};

    static String customerName = "";
    static int bookedRoom = -1;

    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== HOTEL RESERVATION SYSTEM =====");
            System.out.println("1. View Available Rooms");
            System.out.println("2. Book Room");
            System.out.println("3. Cancel Reservation");
            System.out.println("4. View Booking Details");
            System.out.println("5. Exit");
            System.out.print("Enter your choice: ");

            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    viewRooms();
                    break;

                case 2:
                    bookRoom();
                    break;

                case 3:
                    cancelReservation();
                    break;

                case 4:
                    viewBooking();
                    break;

                case 5:
                    System.out.println("Thank You!");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }

        } while (choice != 5);
    }

    static void viewRooms() {

        System.out.println("\nAvailable Rooms:");

        for (int i = 0; i < roomNumbers.length; i++) {

            if (available[i]) {

                System.out.println("Room No: " + roomNumbers[i]
                        + " | Type: " + roomTypes[i]);
            }
        }
    }

    static void bookRoom() {

        sc.nextLine();

        System.out.print("Enter Customer Name: ");
        customerName = sc.nextLine();

        System.out.print("Enter Room Number: ");
        int roomNo = sc.nextInt();

        for (int i = 0; i < roomNumbers.length; i++) {

            if (roomNumbers[i] == roomNo && available[i]) {

                System.out.print("Enter Payment Amount: ");
                double payment = sc.nextDouble();

                System.out.println("Payment Successful: Rs. " + payment);

                available[i] = false;
                bookedRoom = roomNo;

                System.out.println("Room Booked Successfully!");
                return;
            }
        }

        System.out.println("Room Not Available!");
    }

    static void cancelReservation() {

        System.out.print("Enter Room Number to Cancel: ");
        int roomNo = sc.nextInt();

        for (int i = 0; i < roomNumbers.length; i++) {

            if (roomNumbers[i] == roomNo && !available[i]) {

                available[i] = true;
                customerName = "";
                bookedRoom = -1;

                System.out.println("Reservation Cancelled Successfully!");
                return;
            }
        }

        System.out.println("No Booking Found!");
    }

    static void viewBooking() {

        if (bookedRoom == -1) {

            System.out.println("No Booking Available.");
        } else {

            System.out.println("\nCustomer Name: " + customerName);
            System.out.println("Booked Room: " + bookedRoom);
        }
    }
} CodeAlpha.HotelReservationSystem
 Very good
