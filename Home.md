Welcome to the crypto-trading wiki!
import React, { useState, useEffect } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Table } from "@/components/ui/table";
import io from "socket.io-client";

const socket = io("wss://stream.binance.com:9443/ws/btcusdt@trade");

const Dashboard = () => {
  const [marketData, setMarketData] = useState([]);
  const [clients, setClients] = useState([
    { id: 1, name: "Client A", status: "Active", balance: 5000 },
    { id: 2, name: "Client B", status: "Inactive", balance: 3000 },
  ]);

  useEffect(() => {
    socket.on("message", (data) => {
      const trade = JSON.parse(data);
      setMarketData((prevData) => [{ price: trade.p, time: trade.T }, ...prevData.slice(0, 9)]);
    });
    return () => socket.off("message");
  }, []);

  return (
    <div className="p-4">
      <h1 className="text-xl font-bold mb-4">Crypto Trading Dashboard</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        <Card>
          <CardContent>
            <h2 className="text-lg font-semibold">Live Market Data</h2>
            <Table>
              <thead>
                <tr>
                  <th>Price</th>
                  <th>Time</th>
                </tr>
              </thead>
              <tbody>
                {marketData.map((trade, index) => (
                  <tr key={index}>
                    <td>{trade.price}</td>
                    <td>{new Date(trade.time).toLocaleTimeString()}</td>
                  </tr>
                ))}
              </tbody>
            </Table>
          </CardContent>
        </Card>
        <Card>
          <CardContent>
            <h2 className="text-lg font-semibold">Clients</h2>
            <Table>
              <thead>
                <tr>
                  <th>Name</th>
                  <th>Status</th>
                  <th>Balance</th>
                  <th>Actions</th>
                </tr>
              </thead>
              <tbody>
                {clients.map((client) => (
                  <tr key={client.id}>
                    <td>{client.name}</td>
                    <td>{client.status}</td>
                    <td>${client.balance}</td>
                    <td>
                      <Button variant="outline">Manage</Button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </Table>
          </CardContent>
        </Card>
      </div>
    </div>
  );
};

export default Dashboard;