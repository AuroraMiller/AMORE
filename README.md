# AMORE
Empowerment: Art sales, gathering reference and donations of time and experiences. 
git init
git remote add origin https://github.com/yourusername/empowerlink-app.git
git add .
git commit -m "Initial commit"
git push -u origin main
import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";

export default function EmpowerLinkApp() {
  return (
    <div className="min-h-screen bg-gray-50 p-6">
      <h1 className="text-3xl font-bold mb-6 text-center">EmpowerLink</h1>

      <Tabs defaultValue="groups" className="w-full max-w-4xl mx-auto">
        <TabsList className="grid grid-cols-3">
          <TabsTrigger value="groups">Support & Travel Groups</TabsTrigger>
          <TabsTrigger value="charity">Art & Charity</TabsTrigger>
          <TabsTrigger value="career">Career Tools</TabsTrigger>
        </TabsList>

        <TabsContent value="groups">
          <Card className="mt-4">
            <CardContent className="space-y-4">
              <h2 className="text-xl font-semibold">Find or Start a Group</h2>
              <Input placeholder="Search for support or travel groups..." />
              <Button>Create Group</Button>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="charity">
          <Card className="mt-4">
            <CardContent className="space-y-4">
              <h2 className="text-xl font-semibold">Support Through Art</h2>
              <Input placeholder="Find artists or charities to support..." />
              <Button>Donate Art or Funds</Button>
            </CardContent>
          </Card>
        </TabsContent>

        <TabsContent value="career">
          <Card className="mt-4">
            <CardContent className="space-y-4">
              <h2 className="text-xl font-semibold">Career Growth & Education</h2>
              <Input placeholder="Search certifications, jobs, or resume tools..." />
              <Button>Access Career Resources</Button>
            </CardContent>
          </Card>
        </TabsContent>
      </Tabs>
    </div>
  );
}

