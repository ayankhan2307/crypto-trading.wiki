import React, { useState, useEffect } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Table } from "@/components/ui/table";
import { Input } from "@/components/ui/input";
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer } from "recharts";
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
      setMarketData((prevData) => [{ price: trade.p, time: new Date(trade.T).toLocaleTimeString() }, ...prevData.slice(0, 19)]);
    });
    return () => socket.off("message");
  }, []);

  return (
    <div className="p-6 bg-gray-900 min-h-screen text-white">
      <h1 className="text-2xl font-bold mb-6 text-center">Crypto Trading Dashboard</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
        <Card className="bg-gray-800 shadow-lg rounded-2xl">
          <CardContent>
            <h2 className="text-lg font-semibold mb-4">Live Market Data</h2>
            <ResponsiveContainer width="100%" height={300}>
              <LineChart data={marketData.reverse()}>
                <XAxis dataKey="time" stroke="#fff" />
                <YAxis stroke="#fff" />
                <Tooltip />
                <Line type="monotone" dataKey="price" stroke="#4CAF50" strokeWidth={2} />
              </LineChart>
            </ResponsiveContainer>
          </CardContent>
        </Card>
        <Card className="bg-gray-800 shadow-lg rounded-2xl">
          <CardContent>
            <h2 className="text-lg font-semibold mb-4">Clients</h2>
            <Input placeholder="Search clients..." className="mb-4 text-black" />
            <Table>
              <thead>
                <tr>
                  <th>Name</th>
                  <th>Status</th>
                  <th>Balance</th>
                  <th>Actions</th>