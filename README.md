import java.util.Scanner;

public class TicketRewards {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        System.out.print("Enter your name: ");
        String name=sc.nextLine();
        int totalTickets = 0;
        final int GRAND_PRIZE_TICKETS = 100000;
        final double TICKET_COST = 0.50;

        String choice = "yes";

        while (choice.toLowerCase().equals("yes")) 
        {

            System.out.print("How many tickets would you like to purchase? ");
            int tickets = sc.nextInt();

            totalTickets += tickets;

            double totalCost = totalTickets * TICKET_COST;
            int rewards = totalTickets / 5000;
            int ticketsNeeded = GRAND_PRIZE_TICKETS - totalTickets;

            System.out.println("\n-------------------------------");
            System.out.println("       PURCHASE SUMMARY       ");
            System.out.println("-------------------------------");
            System.out.println("Tickets purchased today: " + tickets);
            System.out.println("Total tickets so far:    " + totalTickets);
            System.out.println("Total cost so far:       $" + totalCost);
            System.out.println("Rewards earned:          " + rewards);

            if (ticketsNeeded > 0) {
                System.out.println("Tickets until grand prize: " + ticketsNeeded);
            } else {
                System.out.println("🎉 Congratulations! You won the $100,000 grand prize! 🎉");
            }

            System.out.println("-------------------------------\n");

            System.out.print("Would you like to purchase more tickets (yes/no)? ");
            choice = sc.next();
            System.out.println();
        }

        System.out.println("Thank you for using the Ticket Rewards System!");
    }
}
